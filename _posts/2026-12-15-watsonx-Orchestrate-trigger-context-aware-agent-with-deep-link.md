---
title: How to Trigger a Context-Aware watsonx Orchestrate Agent with a Deep Link
date: 2026-12-15 09:03:00 +/-0000
layout: post
author: [adamdeleeuw]
image: /assets/img/2026-12-15-watsonx-Orchestrate-trigger-context-aware-agent-with-deep-link/banner.png
---
In this blog I share a sample application that shows how to make a watsonx Orchestrate agent initiate a conversation with the user, in response to a button press or 'deep link' which provides the agent with context.

My requirements were as follows:

- A web page displays a fake internet banking site. It is assumed that the user has authenticated, and their userid is associated with a 'platinum' account tier.
- The web page displays three savings products.
- The web page includes an agent, which is initially minimised.
- When the user clicks on an "Apply Now" button for one of the savings accounts, or clicks a 'deep link' from an email, the chat window opens and the agent initiates a conversation with the context of the user's identity, their account tier and the product they wish to apply for. <b>The user does not need to initiate the conversation.</b>
- The agent offers to answer questions about the account, or start the application process.

Here's an image of the working sample:

![bankingAgent](/assets/img/2026-12-15-watsonx-Orchestrate-trigger-context-aware-agent-with-deep-link/deep_link_agent.png)

## Example source code

The source code can be found [here](https://github.com/deleeuwblue/wxO-trigger-agent-deep-link).

## Components

The following components are used:

- watsonx Orchestrate Agent.
- watsonx Orchestrate Python tool to return account details so the agent can answer questions.
- watsonx Orchestrate Agentic workflow to present the relevant application form.
- Static HTML page to render the savings accounts and simulate the logged in user.
- Node.js server component to generate a signed JWT representing the user.
- Associated JavaScript which adds the watsonx Orchestrate embedded client to the HTML page, and manages sending context and triggering the agent.

## Setup

Refer to the README to perform the following steps:

- Import tools & agent.
- Deploy the agent to the watsonx Orchestrate Live environment.
- Generate the JavaScript snippet that shows the settings required to render the agent with the watsonx Orchestrate embedded client. Copy the agent ID etc to the sample's .env file.
- Enable security on watsonx Orchestrate to enforce authenticated, signed communication between your embedded client and watsonx Orchestrate.

## How the page renders

### 1. Integration points

The Node.js server (server/server.js) serves the static landing page and assets (web/index.html). The browser executes the JS code (web/app.js):
```html
<script src="app.js"></script>
```

The HTML provides an empty mount node:
```html
<div id="root"></div>
```

The JavaScript in 'web/app.js' uses this ID as the anchor where the watsonx Orchestrate chat widget loader mounts itself onto the page.

The chat widget loads with the page and starts **minimised** (launcher bubble only). Pressing Apply now opens the window and starts the journey. Alternatively, if the page is loaded via a deep link, for example where the user already chose the savings product by clicking it from an email, the page loads with the chat widget **open**.

### 2. Dynamically modifying the page

The HTML defines placeholders for customer information on 'web/index.html'

```html
Signed in as <strong id="customer-name">&hellip;</strong>
...
<span class="tier-badge" id="customer-tier">Platinum Current Account</span>
```

The script web/app.js is wrapped in an Immediately Invoked Function Expression (IIFE). During initialization it:

1. Fetches configuration from the server endpoint /config.json. The server returns hardcoded customer data & values from the '.env'.
2. Locates these DOM elements using their IDs.
3. Overwrites their content with customer values from the configuration.
4. Performs product scraping to build a list of all product cards in the HTML.
5. Binds button listeners.
6. Loads the embedded chat widget.

### 3. JWT request

When the embedded chat is first loaded by the function loadChat() in web/app.js, it fetches an initial token using function fetchToken() which issues a direct fetch request to the backend server (server/server.js) on /createJWT. The server generates the cryptographically signed JWT with the RS256 algorithm using its local private key, and returns the JWT as plain text (a production-ready application would of course validate the request is coming from an authenticated, authorised bank customer before issuing the JWT). The JWT is attached to the orchestration configuration structure:

```javascript
const token = await fetchToken();
const configuration = {
  ...
  token,
  chatOptions: { ... }
};
```

Token expiration is handled by a binding from the widget's authTokenNeeded to onAuthTokenNeeded() in web/app.js.

The JWT serves multiple functions:

- Authentication: It proves to watsonx Orchestrate that the connection is coming from an authorized, authenticated bank customer.
- Context Passing: The payload of the signed JWT contains user context (customer ID, customer name, account tier), which cannot be tampered with.
- Agent customisation: Because the agent reads these context variables, it can immediately offer the user personalized behavior like greeting them by name or automatically calculating an increased interest rate based on their "Platinum" account tier.

## How the agent launch works

When a user clicks Apply now (or visits a deep-link such as `?journey=savings-apply&product=5-year-fixed`), the following launch sequence is triggered:

1. Highlight Product: The JavaScript toggles a `.selected` CSS class on the active product card to visually highlight it.
2. Retrieve Context: The JavaScript intercepts outgoing chat messages using the `pre:send` lifecycle hook of the widget. It attaches contextual variables (`journey`, `selected_product`, `selected_product_name`, and `entry_point`) directly to the chat's context so the backend agent understands what product the user clicked. There is a clear separation of concerns with a dual channel context strategy:
    - Signed JWT: Tamper-proof identity (customer ID, name, account tier)
    - pre:send lifecycle hook: Dynamic navigation state (journey, product, entry point - i.e. Apply Now button or email link)
3. Launch Notification: The JavaScript brings up the chat window and sends a silent initial trigger message to the agent using `chat.send(..., { silent: true })`. The user only sees the greeting response from the agent, starting the application journey seamlessly. The initial message is a special prompt engineering handshake `[APPLY_NOW] The customer pressed Apply now on the ${journey.productName}...`
4. The agent instructions explicitly parse [APPLY_NOW] as a trigger to greet and present options rather than treating it as user speech or jumping directly into the form.

## Advanced UI considerations

- If the page is loaded by a deep link, by default the widget is shown minimised. The widget's `view:pre:change` event is used to determine the entry point and therefore determine if the widget should initially be minimised or show the chat window. Without this, the `chatLoaded` event on initial load would render the widget's initial default view (usually the minimised launcher bubble). Using `view:pre:change` gives the opportunity to dynamically change the view state before the `chatLoaded` event changes the view.
- If a user clicks a different product after a conversation has already started, the widget's `chat.restartConversation()` is used to reset the chat history. 

## The agentic workflow

The agent invokes the workflow (agent/savings_application_flow.py) which takes `product_id`, `customer_id`, `customer_name`, `current_account_tier` as inputs. The workflow performs the following steps:

1. Looks up the terms and the rate for this customer (Platinum adds 0.50% for the first year).
2. Branch on `product_id`: Easy Access gets a short form (deposit, funding source); the fixed terms also ask what to do at maturity.
3. Submits the application. The tool either **accepts** it, **refers** deposits over £100,000 for manual review, or **rejects** deposits below the account minimum. The outcome is shown in the chat.

![bankingAgent](/assets/img/2026-12-15-watsonx-Orchestrate-trigger-context-aware-agent-with-deep-link/agentic_workflow.png)

## Trying it out

- Press Apply now on 5-Year Fixed Saver. The assistant opens and greets "Alex" without any typing. The agent offers questions or the application. It quotes a rate of 4.95% (4.45% + 0.50% Platinum bonus for year one).
- Choose to apply. The form appears with the fixed-term fields. Try Easy Access for the shorter form.
- Also try the deep link approach: `http://127.0.0.1:5555/?journey=savings-apply&product=1-year-fixed`