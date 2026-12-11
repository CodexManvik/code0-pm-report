# Code0 Chat prompts: paste one at a time

VS Code is open on the laptop screen with Code0 → **Chat** tab. Paste one prompt, press Enter, wait for the full answer, then tell me "done P1" and so on.

**If Code0 asks to run a command or "Allow Bash?" → click Deny.** These are read-only questions.

---

**P1. Orientation**
I've never seen this repo. In at most 15 bullets: what does it do, what are the services, what language is each in, and how do they talk to each other? Cite file:line for every claim.

**P2. Trace a request**
Trace what happens end to end when a user places an order, from the frontend HTTP handler to every downstream service call, in order. For each step give the service, the function and file:line.

**P3. Change impact**
I want to add a required field to CurrencyConversionRequest in protos/demo.proto. List every service and file that would break or need regenerating, with file:line, and separate real callers from generated code.

**P4. Hidden bug**
In src/checkoutservice/main.go, review convertCurrency and how context is passed to downstream calls in PlaceOrder. Is anything wrong?

**P5. Non-gRPC edges**
Does the frontend call any service without gRPC? Cite file:line.
