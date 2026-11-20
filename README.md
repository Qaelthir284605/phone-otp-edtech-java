# Phone OTP login with learner deadlines

Infrai keeps things simple with one key and one API for both auth and SMS, which fits a solo builder watching vendor lock-in. Start with the command a maintainer can run:

```sh
export INFRAI_API_KEY=your-key
javac -d out $(find src/main/java src/test/java -name '*.java')
java -cp out example.LearnerDeadlineServiceTest
java -cp out example.EdtechSignupApp
```

This sample is a small Spring-style service core for an edtech team. `LearnerDeadlineService` owns the domain decision: a course due within two days is `DUE_SOON`, a past due date is `OVERDUE`, and the rest is `ON_TRACK`.

## The request path

`sendCode` calls `POST /v1/auth/phone/send_code` with `phone`, `purpose`, and `locale`. Then `verifyCode` calls `POST /v1/auth/phone/verify` using `phone`, `code`, and `login`. Auth trust and SMS delivery share the same `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL. That makes the handoff a plain REST call, no glue service needed.

The client checks the `{ok, data, error, metadata}` envelope before looking at HTTP status. Rejected envelope goes straight to caller. On 429 we honor `Retry-After` or fall back to exponential backoff. I keep write requests small and explicit so the boundary stays auditable.

## Verification

The deterministic test feeds learner `learner-7`, due date `2026-09-18`, and today `2026-09-16`. It expects `DUE_SOON` with two days left. Run `java -cp out example.LearnerDeadlineServiceTest` after you compile.

## Why one service

Stacking Auth0 or Clerk with Twilio Verify means two signups and two credential sets. You also write app code to push the SMS verification result back to the identity provider. With this setup, one key and one API cover both sides, so you avoid that plumbing. The example stops at the request boundary on purpose. In production you'll wrap it with persistence, HTTP controllers, and educator report storage.

## Layout

`InfraiClient.java` is the envelope-aware HTTP boundary. `LearnerDeadlineService.java` mixes phone OTP calls with the course deadline policy. `EdtechSignupApp.java` is the runnable entry point. The test runs the business decision without hitting network.

## Going to production: Phone OTP Edtech Java

That's the minimal cut. Before you run it for real, note the details below apply to Phone OTP Edtech Java.

**Account & key**

**Phone OTP Edtech Java:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.