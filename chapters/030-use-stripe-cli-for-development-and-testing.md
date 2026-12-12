# 30. Use Stripe CLI for development and testing

The Stripe CLI is a command-line tool for interacting with Stripe during development. It can help you authenticate a local CLI session, forward test webhook events to a local endpoint, trigger test events, and inspect command output. It is especially useful when a local server is not reachable from Stripe over the public internet.

This chapter introduces a safe local workflow. Commands and options can change, so consult the current Stripe CLI reference for your operating system and version.

## Learning goals

After this chapter, you should be able to:

- explain why local webhook forwarding is useful;
- start a local listener and forward events to an application route;
- use the listener's local signing secret for verification;
- trigger test events and inspect the result;
- distinguish the CLI's local webhook secret from deployed endpoint secrets;
- stop the listener and protect CLI credentials.

## Why use the CLI?

Stripe needs to send webhook requests to a reachable endpoint. A development server such as `localhost:4242` is normally not publicly reachable. The CLI can establish a local forwarding session: Stripe sends test events to the CLI, and the CLI forwards them to your local route.

This lets you test:

- whether your endpoint receives an event;
- whether raw-body signature verification works;
- how your handler responds to different event types;
- how local database updates and job queues behave;
- whether duplicate events are handled safely.

Forwarding is a development convenience. It does not replace configuring and monitoring a production webhook endpoint.

## A typical local workflow

1. Start your application locally and confirm the webhook route path.
2. Open a second terminal in the project and start the Stripe CLI listener.
3. Forward selected test events to your local route.
4. Copy the signing secret printed for that listener into your local ignored environment configuration.
5. Confirm the application verifies the signature and logs a sanitized event ID/type.
6. Trigger a test event or complete a test checkout flow.
7. Inspect the endpoint response and local order state.
8. Stop the listener when finished and do not commit its credentials.

Example command shape:

```bash
stripe listen --forward-to localhost:4242/webhooks/stripe
```

The CLI prints a webhook signing secret for the forwarding listener. Use that secret only for the local listener configuration. It is not your API key and not the signing secret for a deployed endpoint. Avoid sharing it or placing it in screenshots.

## Authenticate the CLI

Some CLI commands require the CLI to authenticate with a Stripe account. Follow the current Stripe CLI login instructions. The CLI's local authentication is separate from the GitHub CLI or your Git credentials. Use the intended Stripe test account and do not run account-changing commands unless you understand their effect.

Keep CLI credentials in the tool's protected local storage. Do not export them into source code or paste them into a project README. If your CLI access is no longer needed or a device is lost, follow Stripe's current account/session revocation process.

## Trigger test events

The CLI can trigger sample events for development, for example:

```bash
stripe trigger payment_intent.succeeded
```

This generates a test event scenario. A triggered event may not represent a complete order created by your application; it may contain fixture data. Use it to test that the webhook route can receive and process an event type, not as proof that your production checkout works end to end.

For an end-to-end test, create an order through your application, complete the test payment flow, and verify that the event maps to that exact local order. A fixture event with no local mapping should be handled safely and sent to a test/review path rather than fulfilling an unrelated order.

## Listen only for useful event types

During development, you can filter the events forwarded by the CLI to reduce noise. Choose only the event types your handler needs. Use the current CLI syntax for filtering, since command options can change. Be aware that a filter determines which events reach your local endpoint; it does not change the business logic or create missing events.

Keep the event list documented with the endpoint configuration. When you add a new feature such as subscriptions, refunds, or Connect, revisit the selected events and test the new workflow.

## Signature secret and environment variables

Store the local listener secret in an ignored `.env` file, such as:

```dotenv
STRIPE_WEBHOOK_SECRET=whsec_replace_with_local_listener_secret
```

Do not commit the secret. If you restart the CLI listener and receive a different secret, update the local configuration to match the active listener. A signature error often means the app is using the wrong secret, environment, or body parser.

Local signing secret and production signing secret must remain separate. The test/live event separation described earlier applies to webhooks too.

## Debug the complete path

When an event does not update your order, inspect each step:

1. Did the application create or trigger the expected test event?
2. Is the CLI listener active and forwarding to the correct host and path?
3. Did the local server receive the request?
4. Did signature verification pass with the current local secret and raw body?
5. Did the endpoint durably accept the event and return the expected response?
6. Did your handler find a local order mapping for the fixture or real test object?
7. Did the database transition and fulfillment job succeed?

Use event IDs, local order IDs, and sanitized error categories. Do not debug by printing the webhook secret or every request header.

## Common mistakes

- **Forwarding to the wrong port or route:** Match the local server and registered path.
- **Using the wrong signing secret:** Use the secret for the currently running listener.
- **Committing the local secret:** Keep `.env` ignored and rotate exposed secrets.
- **Treating a trigger fixture as a full checkout:** Test an application-created order end to end too.
- **Sending test events to live configuration:** Keep environments and databases separate.
- **Leaving the listener running unintentionally:** Stop it after local work.
- **Assuming a CLI event proves production endpoint health:** Production endpoints need their own tests and monitoring.
- **Logging secrets during debugging:** Log safe IDs and event types only.

## Exercises

Try the questions, then check the key.

1. Why is a CLI forwarder useful for a server running on `localhost`?
2. What is the purpose of the signing secret printed by a local listener?
3. Should that local signing secret be used for a production webhook endpoint?
4. What can a CLI-triggered fixture event prove, and what can it not prove?
5. List five steps to inspect when an event does not update an order.
6. Why might a triggered event have no matching local order?
7. Which configuration file should not be committed if it contains the listener secret?
8. Why should you stop the listener when you finish local testing?

### Exercise answers

1. Stripe cannot normally reach a private localhost address directly; the CLI receives and forwards test events to the local route.
2. It lets the local endpoint verify the signature on events forwarded by that listener.
3. No. Production has its own endpoint and signing secret; the local secret is environment-specific.
4. It can prove that a handler receives and processes a sample event type. It does not prove that the application's own order creation, customer flow, or production endpoint works end to end.
5. Check event generation, CLI listener, forward target, local server receipt, signature verification, durable acceptance, order mapping, database update, and job completion.
6. The fixture may use synthetic IDs and data rather than an object created by the local app.
7. The local `.env` file or any other file containing secret values.
8. It limits unintended access/forwarding and avoids leaving a development tool session active unnecessarily.

## Worked challenge: debug a local signature error

**Scenario:** The CLI shows an event was forwarded, but Express returns `400 Invalid webhook signature`. The team copied a `whsec_...` value from a deployed endpoint months ago, and `express.json()` is mounted before the webhook route.

**Solution:**

1. Confirm that the local listener is currently running and note the signing secret it prints for that listener.
2. Update the ignored local `.env` to use that local secret; never commit it.
3. Register the webhook route with raw-body middleware before the general JSON parser consumes the request.
4. Restart the local app so it reads the updated configuration.
5. Trigger another test event and verify the local request signature using the official SDK helper.
6. Log only event ID/type and a sanitized verification result. Do not print the secret.
7. Confirm the event handler safely handles fixture data that may not map to an order.
8. Run an application-created test checkout to verify the complete path, then stop the CLI listener.

The problem had two independent causes: wrong endpoint secret and transformed body. Fixing only one would still leave verification failing.

## Key takeaways

- Stripe CLI forwarding helps deliver test webhooks to a local endpoint.
- Use the local listener's own secret and raw-body verification.
- Triggered fixtures test handler paths, not the whole product checkout.
- Keep CLI and webhook credentials out of source control and logs.
- Diagnose the path from event generation through durable local processing.

## Official references

- [Stripe CLI](https://docs.stripe.com/stripe-cli)
- [Forward events to a local endpoint](https://docs.stripe.com/stripe-cli#forward-events-to-a-local-endpoint)
- [Trigger test events](https://docs.stripe.com/stripe-cli/triggers)
- [Webhook signature verification](https://docs.stripe.com/webhooks/signature)
- [Stripe Node SDK](https://github.com/stripe/stripe-node)
