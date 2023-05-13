Context:
While working on the SQL plugin using Hibernate, the requirement was to compare how the new plugin would compare to the old plugin.

> #todo: add context data from Slack chat

# Tools to generate load

| Tool Name   | Scriptable | Dist. Load | MultiThread | Paid Features                 | Free Features | RPS | VU  | Activity | Comments                                                                  | Accuracy | Stars |
|-------------|------------|------------|-------------|-------------------------------|---------------|-----|-----|----------|---------------------------------------------------------------------------|----------|:------|
| JMeter      | XML+Groovy | Y          |             | NA                            | sdk + visual  |     |     |          | -XML collab & maintain                                                    |          |       |
| ---         |            |            |             |                               |               |     |     |          |                                                                           |          |       |
| Gatling     | Y(JVM)     | Y(Prem)    |             | online dashboard + dist. load | sdk + visual  |     |     | Active   | +visuals, integrate with JVM, <br> -JVM=heavy-HW,not made for URL bashing |          | 6k    |
| K6          | Y(JS)      | Y(Prem)    |             | visuals (online)              | sdk           |     |     | Active   | +JS, low HW(Go)<br>?OSS grant <br> -No Visual                             |          | 20k   |
<details>
    <summary>Click for more tools</summary>

| Tool Name   | Scriptable | Dist. Load | MultiThread | Paid Features                 | Free Features | RPS | VU  | Activity | Comments                                                                  | Accuracy | Stars |
|-------------|------------|------------|-------------|-------------------------------|---------------|-----|-----|----------|---------------------------------------------------------------------------|----------|:------|
| Locust      | Y(PY)      | Y          | N           |                               | sdk           |     |     |          | (+-)Python                                                                |          |       |
| ---         |            |            |             |                               |               |     |     |          |                                                                           |          |       |
| Artillery   | Y(JS)      | Y(Prem)    | NE          | dist. load                    | NE            | NE  | NE  |          | -SLOW(Node)                                                               | N        |       |
| Tsung       | XML        | NE         | NE          | NE                            | NE            | NE  | NE  | Fairly   | -Uses XML                                                                 | N        |       |
| Wrk         | Lua        | NE         | NE          | NE                            | NE            | NE  | NE  | INACTIVE | +needs to be comiled with C-tedious                                       | N        |       |
| ---         |            |            |             |                               |               |     |     |          |                                                                           |          |       |
| Apachebench | N          | NE         | NE          | NE                            | NE            | NE  | NE  |          |                                                                           | N        |       |
| Drill       | N          | NE         | NE          | NE                            | NE            | NE  | NE  |          |                                                                           | N        |       |
| Siege       | N          | NE         | NE          | NE                            | NE            | NE  | NE  |          |                                                                           | N        |       |
| Hey         | N          | NE         | NE          | NE                            | NE            | NE  | NE  |          |                                                                           | N        |       |
| Vegeta      | N          | NE         | NE          | NE                            | NE            | NE  | NE  |          |                                                                           | N        |       |

</details>

***

# Usual Testing Methods

- Capacity Testing (Useful for our use case)
  - Keep increasing the load till the system is unable to handle it.
- Soak Testing
  - constant high traffic for a long period
  - helps find memory leaks
- Scenario Based testing with the distribution of user behavior
  - user logs in and logs out right after, it is not a very valid test
  - user logs in (20% move to page 1, another set moves to page X, another set does logout) + randomized wait times
  - the downstream system is slow to respond(say Twilio integration), how is load handled in that scenario
- Spike Testing (how system behaves when requests increase suddenly(probably more useful for clusters w/ LB))
  - new service becomes popular and a lot of users are signing up with Supertokens
- URL Bashing (not an ideal way to do load tests/but it might be useful for our scenarios)
  - a lot of users are signing up/signing in with Supertokens

***

# What metrics to measure
> #todo: add data from Slack chat

***

# Test/Infra Setup
## [Jetty Web server's way](https://github.com/jetty-project/jetty-perf) 
Found it a little unusual from the way others seem to be doing it
So thought of including

The setup looks like
- Server
  - Your Hosted Application
  - Preferable to be on a separate env
- Loader
  - This is the Tool, that generates the load
  - Preferable not on the same machine
- Probe `<-- the data to be measured from this`
  - Represents an incoming user experience
  - fires of req at 1-2 RPS for analysis 
  - The probe is responsible for recording the metrics

The reason for using the Probe setup is, that it shows what the experience of a single new user would be when the system is under heavy load.  
> More here: [https://www.marcobehler.com/guides/load-testing](https://www.marcobehler.com/guides/load-testing)

## Keycloak way
> #todo: need to copy data from source and simplify.  
> The Keycloak setup is a bit complex it uses k8s, helm, Prometheus, etc as tooling.  
> this makes it complete, but complex.  

***

# What to measure

## Level 1 (provided/derived by data by the load-testing tools)
  - Throughput
  - Latency
  - Status Codes(Pass/Fail)
## Level 2 (provided by platform)
  - CPU 
  - RAM
  - Network 
  - I/O (on the DB side)
## Level 3 (Advanced JVM-specific tools required)
  - GC Pauses
  - Connection Pool
  - `more?`


***


## 🚀 Feature

(A clear and concise description of what the feature is.)

## Implementation details

(Please outline any details about how this feature would e implemented. If you don't know, you can just skip this section.)
> 