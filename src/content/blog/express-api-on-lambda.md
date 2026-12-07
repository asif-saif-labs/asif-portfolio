---
title: "An Express API on Lambda that costs nothing when nobody's using it"
description: "Moving a small Node.js API from an always-on container to Lambda with the Web Adapter, behind CloudFront and WAF. The setup, the cost, and five things that tripped me up."
date: 2026-11-26
tags: [aws, lambda, serverless, api-gateway, cloudfront, cost]
image: "/og/express-api-on-lambda.png"
imageAlt: "Architecture: CloudFront and WAF in front of API Gateway and a Lambda function running an Express app"
---

Most internal tools are idle most of the time. A browser extension and a
small admin console get a burst of requests in the morning, a few during the
day, and nothing overnight or at weekends. Running them on an always-on
container means paying for 730 hours a month to serve maybe a few thousand
requests.

I recently deployed one of these, a Node.js (Express) API with a Postgres
database, on AWS Lambda instead. The app code didn't change. Here's the
setup, what it costs, and what tripped me up on the way.

<div class="spec">
<div class="h"><span class="label">At a glance</span></div>
<dl>
<dt>app</dt><dd>Express + Postgres, code unchanged (Lambda Web Adapter)</dd>
<dt>front door</dt><dd>CloudFront + WAF → API Gateway, locked to CloudFront</dd>
<dt>deploys</dt><dd>GitHub Actions with OIDC, no stored keys</dd>
<dt>cost</dt><dd>~$13–18/month, against ~$42–45 for an always-on container</dd>
<dt>limits</dt><dd>29 s and 10 MB per request; 1–3 s cold start after idle</dd>
</dl>
</div>

## The shape of it

<figure class="wide">
<div class="diagram">
<svg viewBox="0 0 860 712" text-anchor="middle" role="img" aria-labelledby="xl-title xl-desc" xmlns="http://www.w3.org/2000/svg">
<title id="xl-title">Architecture: Express API on AWS Lambda behind CloudFront and WAF</title>
<desc id="xl-desc">Users reach CloudFront with an edge WAF, which adds a secret header and forwards to a regional API Gateway. A regional WAF blocks any request without the header, so direct calls to the execute-api URL get a 403. API Gateway invokes a Lambda function running the unchanged Express app through the Lambda Web Adapter, in private subnets of a VPC. The function talks to Postgres on an existing cluster and, through the NAT gateway, to Secrets Manager (read once at cold start) and the identity provider. GitHub Actions deploys new code to the function and invalidates CloudFront; Terraform owns the infrastructure.</desc>
<defs>
<marker id="xl-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0 0L10 5L0 10z"/></marker>
<marker id="xl-a-sec" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah sec" d="M0 0L10 5L0 10z"/></marker>
<marker id="xl-a-dep" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah dep" d="M0 0L10 5L0 10z"/></marker>
<marker id="xl-a-bad" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah bad" d="M0 0L10 5L0 10z"/></marker>
</defs>
<rect class="zone" x="190" y="318" width="420" height="236" rx="10"/>
<text class="m" x="204" text-anchor="start" y="337">VPC · PRIVATE SUBNETS</text>
<rect class="bx" x="200" y="20" width="400" height="52" rx="8"/>
<text class="t" x="400" y="42">Users</text>
<text class="s" x="400" y="60">browser extension · admin console</text>
<path class="e" d="M400 72V108" marker-end="url(#xl-a)"/>
<text class="s" x="412" y="95" text-anchor="start">HTTPS · custom domain</text>
<rect class="bx" x="200" y="110" width="400" height="64" rx="8"/>
<text class="t" x="400" y="133">CloudFront + edge WAF</text>
<text class="s" x="400" y="151">managed rules · per-IP rate limit</text>
<text class="s" x="400" y="166">no caching: it's there for the domain and the WAF</text>
<path class="e sec" d="M400 174V222" marker-end="url(#xl-a-sec)"/>
<text class="s l-sec" x="412" y="203" text-anchor="start">adds X-Origin-Verify: &lt;secret&gt;</text>
<rect class="bx sec" x="200" y="224" width="400" height="64" rx="8"/>
<text class="t" x="400" y="247">API Gateway (REST, regional)</text>
<text class="s" x="400" y="265">regional WAF: no secret header → 403</text>
<text class="s" x="400" y="280">ANY / and ANY /{proxy+} → Lambda</text>
<rect class="bx bad" x="20" y="232" width="150" height="48" rx="8"/>
<text class="s l-bad" x="95" y="252">direct call to the</text>
<text class="s l-bad" x="95" y="268">execute-api URL</text>
<path class="e bad" d="M170 256H198" marker-end="url(#xl-a-bad)"/>
<text class="s l-bad" x="95" y="300">blocked by the origin lock</text>
<path class="e" d="M400 288V340" marker-end="url(#xl-a)"/>
<rect class="bx key" x="210" y="342" width="380" height="96" rx="8"/>
<text class="t" x="400" y="366">Lambda + Web Adapter layer</text>
<text class="s" x="400" y="385">Express app unchanged: app.listen(8080)</text>
<text class="s" x="400" y="402">readiness check: GET /healthz</text>
<text class="s" x="400" y="419">10 concurrent × pool of 2 = max 20 DB connections</text>
<path class="e" d="M300 438V472" marker-end="url(#xl-a)"/>
<path class="e" d="M500 438V472" marker-end="url(#xl-a)"/>
<rect class="bx" x="210" y="474" width="180" height="62" rx="8"/>
<text class="t" x="300" y="498">Postgres</text>
<text class="s" x="300" y="517">existing cluster, own DB + role</text>
<rect class="bx" x="410" y="474" width="180" height="62" rx="8"/>
<text class="t" x="500" y="498">NAT gateway</text>
<text class="s" x="500" y="517">existing, outbound only</text>
<path class="e" d="M480 536V568H295V588" marker-end="url(#xl-a)"/>
<path class="e" d="M520 536V588" marker-end="url(#xl-a)"/>
<rect class="bx" x="200" y="590" width="190" height="62" rx="8"/>
<text class="t" x="295" y="614">Secrets Manager</text>
<text class="s" x="295" y="633">read once at cold start</text>
<rect class="bx" x="410" y="590" width="190" height="62" rx="8"/>
<text class="t" x="505" y="614">Identity provider</text>
<text class="s" x="505" y="633">OIDC sign-in for /admin</text>
<rect class="bx dep" x="640" y="110" width="200" height="220" rx="8"/>
<text class="m l-dep" x="654" text-anchor="start" y="132">DEPLOY · GITHUB ACTIONS</text>
<text class="s" x="654" y="160" text-anchor="start">1  build lambda.zip</text>
<text class="s" x="654" y="186" text-anchor="start">2  OIDC → AWS role (no keys)</text>
<text class="s" x="654" y="212" text-anchor="start">3  upload the zip to S3</text>
<text class="s" x="654" y="238" text-anchor="start">4  update-function-code</text>
<text class="s" x="654" y="264" text-anchor="start">5  invalidate CloudFront</text>
<text class="s" x="654" y="290" text-anchor="start">6  smoke test GET /healthz</text>
<text class="s" x="670" y="307" text-anchor="start">(runs SELECT 1)</text>
<path class="e dep" d="M640 150H602" marker-end="url(#xl-a-dep)"/>
<text class="s l-dep" x="621" y="143">5</text>
<path class="e dep" d="M700 330V392H592" marker-end="url(#xl-a-dep)"/>
<text class="s l-dep" x="646" y="384">4  new code</text>
<rect class="bx" x="640" y="474" width="200" height="62" rx="8"/>
<text class="t" x="740" y="498">Terraform</text>
<text class="s" x="740" y="517">owns infra, ignores code hash</text>
<path class="e" d="M200 690H230"/><text class="s" x="238" y="694" text-anchor="start">request</text>
<path class="e sec" d="M310 690H340"/><text class="s" x="348" y="694" text-anchor="start">origin lock</text>
<path class="e dep" d="M440 690H470"/><text class="s" x="478" y="694" text-anchor="start">deploy</text>
<path class="e bad" d="M550 690H580"/><text class="s" x="588" y="694" text-anchor="start">blocked</text>
</svg>
</div>
<figcaption>The request path, the origin lock and the deploy path. Only CloudFront can reach the API, and the function sits in private subnets next to the database.</figcaption>
</figure>

- **Lambda Web Adapter** is the piece that makes this painless. It's an AWS
  Lambda layer that starts your normal web server and turns Lambda events into
  plain HTTP requests on a local port. The Express app still calls
  `app.listen(8080)`. No `serverless-http` wrapper, no handler rewrite, and
  the same code runs locally with `node src/index.js`.
- **API Gateway** proxies every path (`ANY /` and `ANY /{proxy+}`) to the
  function.
- **CloudFront** gives a stable custom domain and the edge WAF (managed rules
  and a per-IP rate limit). It doesn't cache anything; it's there for the
  domain and the WAF.
- **A regional WAF on the API stage** blocks every request that doesn't carry
  a secret header CloudFront adds. Without it, anyone who finds the
  `execute-api` URL can skip the edge WAF entirely.
- **Lambda in private subnets** so it can reach the database, with outbound
  traffic through the existing NAT gateway.

The Lambda settings that matter:

```hcl
handler = "run.sh"   # a 2-line script: exec node src/lambda.js
layers  = [local.web_adapter_layer_arn]

environment {
  variables = {
    AWS_LAMBDA_EXEC_WRAPPER      = "/opt/bootstrap"
    AWS_LWA_PORT                 = "8080"
    AWS_LWA_READINESS_CHECK_PATH = "/healthz"
    AWS_LWA_ASYNC_INIT           = "true"
  }
}

reserved_concurrent_executions = 10
```

## Secrets and the database

The function reads one Secrets Manager secret at cold start, before the app
loads, and puts its keys into `process.env`:

```js
const { SecretString } = await new SecretsManagerClient({}).send(
  new GetSecretValueCommand({ SecretId: process.env.APP_SECRET_ARN })
);
Object.assign(process.env, JSON.parse(SecretString));
await import("./index.js");
```

So no secret sits in a Lambda environment variable, in Terraform state or in
GitHub.

The database is the part that needs thought. Each Lambda instance holds its
own connection pool, so the worst case is *concurrency × pool size*. I capped
the function at 10 concurrent instances and the pool at 2, so it can never
open more than 20 connections, whatever the traffic does. That's also a cost
and abuse cap.

The app gets its own database and its own login role on an existing cluster.
A new RDS instance just for this would have cost more than everything else
put together and undone the point of the exercise.

## Deploys

The infrastructure lives in Terraform. The app repo's workflow only ships
code:

1. Build `lambda.zip`.
2. Assume an AWS role with GitHub OIDC (no stored keys).
3. Upload the zip to S3 and run `aws lambda update-function-code`, then
   `aws lambda wait function-updated-v2`.
4. Invalidate CloudFront.
5. Smoke test: `curl` the `/healthz` endpoint, which runs `SELECT 1` against
   the database. If that passes, the secret, network and database user all
   work.

Terraform ignores the function's code hash, so a release never shows up as
drift.

## What it costs

For a low-traffic internal tool, at roughly on-demand prices in a US region:

| Item | Lambda setup | Always-on container |
|---|---|---|
| Compute | ~$0 (inside the Lambda free tier at a few thousand requests a day) | ~$18/month (0.5 vCPU, 1 GB, running 24/7) |
| Load balancer or API front | ~$0.01 (API Gateway, per request) | ~$17/month (a dedicated load balancer) |
| Secret, logs, CloudFront | ~$1–2/month | about the same |
| WAF | ~$12–16/month (two web ACLs) | ~$6–8/month (one) |
| **Total** | **~$13–18/month** | **~$42–45/month** |

The WAF ends up being the largest line. If a tool only needs to be reachable
from the office or a VPN, drop the edge WAF and keep only the origin lock, and
the whole thing is close to free. If the container would have shared an
existing load balancer, the gap is smaller, but the compute saving remains.

It isn't the right fit for everything. API Gateway caps a request at
**29 seconds** and **10 MB**. A cold start adds 1–3 seconds to the first
request after the app has been idle. Long-running jobs, websockets and
anything that streams large files belong on a container. But for small CRUD
APIs, admin consoles, webhooks and tools a team uses a few times a day, it's
hard to beat.

## Five things that tripped me up

### 1. A placeholder that returns 5xx looks like a timeout

Terraform created
the function with a placeholder app that answered `503 not deployed` on every
path. Every request then took 29 seconds and ended in
`{"message": "Endpoint request timed out"}`. The Web Adapter treats any 5xx
from the readiness path as "not ready yet" and keeps waiting, so API Gateway
gives up first. Make the placeholder's `/healthz` return 200.

### 2. An old provider can't create the runtime you want

The Terraform stack
was pinned to an older AWS provider that didn't know the newest Node.js
runtime. I created the function on a runtime the provider accepted, put
`runtime` in `ignore_changes`, and switched it once in the console before the
first deploy. Write that down, or the next person will wonder why Terraform
and the console disagree.

### 3. The deploy role refused the GitHub token

The organisation uses
GitHub's immutable OIDC subject, so the token's `sub` was
`repo:org@<id>/repo@<id>:environment:production`, not the name-based form my
trust policy expected. I've written about this one before:
[GitHub Actions can't assume your AWS role?](/blog/github-oidc-immutable-subject/)

### 4. The identity provider wants the redirect URI exactly

The admin
console sends `https://<domain>/admin/` with a trailing slash. The OIDC app
had no entry for the new domain yet and returned a 400 saying the redirect
URI wasn't registered. A quick way to check without a browser:

```sh
curl -s -o /dev/null -w "%{http_code}\n" \
  "https://<idp>/oauth2/v1/authorize?client_id=<id>&response_type=code&scope=openid&redirect_uri=<url-encoded>&state=x&nonce=x&code_challenge=<challenge>&code_challenge_method=S256"
```

302 means the URI is accepted; 400 means it isn't.

### 5. CloudFront and API Gateway can't both own the hostname

My first
version used an API Gateway custom domain. Moving to CloudFront meant removing
that domain first, because an alias can only sit on one distribution. I did
it in two applies: remove the custom domain and switch the API to regional,
then add CloudFront, the WAFs and the origin lock. Nothing pointed at the
domain yet, so there was no traffic to protect.

## Would I do it again?

Yes, for this kind of app. It took a couple of working days end
to end, most of it on edge security and the gotchas above, not on Lambda
itself. The next one will be quicker, since the Terraform module and the
deploy workflow are reusable as they are.

If you have a small API sitting on a container that's idle most of the day,
it's worth a look.
