Production-Grade Rate Limiter

You are asked to build a reusable rate-limiting library that backend services can embed to control request traffic and prevent overload. The library must support multiple rate-limiting algorithms, multiple scopes, dynamic configuration.

You must implement:

class RateLimiter:
def **init**(self, config: RateLimiterConfig):
...

    def allow_request(self, context: dict, timestamp: int) -> bool:
        ...

timestamp is a monotonically non-decreasing integer representing seconds.

1. Configuration Format

Your implementation receives a RateLimiterConfig object with the following fields:

RateLimiterConfig(
strategy: str, # "token_bucket", "leaky_bucket", "sliding_window_log"
global_limit: dict, # algorithm-specific configuration
tenant_limits: dict[str, dict], # per-tenant limits
user_limits: dict[str, dict], # per-user limits
ip_limits: dict[str, dict] # per-IP limits
)

Each limit block contains parameters specific to the chosen strategy:

2. Supported Rate-Limiting Algorithms
   A. Token Bucket
   {
   "capacity": int,
   "refill_rate": int # tokens added per second
   }

Rules:

Bucket has capacity tokens max.

Each request consumes 1 token.

Tokens refill at refill_rate per second.

If bucket is empty → reject request.

B. Leaky Bucket
{
"capacity": int,
"leak_rate": int # requests drained per second
}

Rules:

Incoming requests enqueue into a bucket of size capacity.

Bucket drains leak_rate requests per second.

If bucket is full → reject request.

C. Sliding Window Log
{
"window_size": int, # seconds
"max_requests": int
}

Rules:

Maintain a list of timestamps for each key.

A request is allowed if the count of timestamps in the last window_size seconds is below max_requests.

Otherwise → reject request.

3. Scopes

Every request includes:

context = {
"tenant_id": str,
"user_id": str,
"ip": str
}

You must evaluate rate limits for four scopes:

Scope Key Format
Global "global"
Tenant "tenant:{tenant_id}"
User "user:{user_id}"
IP "ip:{ip}"

A request is blocked if ANY scope rejects it.

5. Function Output

Return:

True → request is allowed
False → request is denied

6. Constraints

1 ≤ capacity ≤ 10⁶

1 ≤ max_requests ≤ 10⁷

1 ≤ refill_rate, leak_rate ≤ 10⁶

1 ≤ window_size ≤ 600

Up to 10k tenants

Up to 1M users

allow_request() must be O(1) amortized

Sliding window log may use a queue or deque

7. Required Interface

Every algorithm must implement:

allow_request(context, timestamp: int) -> bool

8. Testable LeetCode-Style Examples

These three examples will also be used to validate your submission.

Example 1 — Token Bucket (Local Mode)

Input

{
"config": {
"strategy": "token_bucket",
"global_limit": { "capacity": 3, "refill_rate": 1 },
"tenant_limits": {},
"user_limits": {},
"ip_limits": {}
},
"requests": [
{ "context": {"tenant_id": "t", "user_id": "u", "ip": "1.1.1.1"}, "timestamp": 0 },
{ "context": {"tenant_id": "t", "user_id": "u", "ip": "1.1.1.1"}, "timestamp": 0 },
{ "context": {"tenant_id": "t", "user_id": "u", "ip": "1.1.1.1"}, "timestamp": 0 },
{ "context": {"tenant_id": "t", "user_id": "u", "ip": "1.1.1.1"}, "timestamp": 0 },
{ "context": {"tenant_id": "t", "user_id": "u", "ip": "1.1.1.1"}, "timestamp": 2 }
]
}

Output

[true, true, true, false, true]

Example 2 — Leaky Bucket (Tenant Scope)

Input

{
"config": {
"strategy": "leaky_bucket",
"global_limit": { "capacity": 100, "leak_rate": 100 },
"tenant_limits": {
"tenant123": { "capacity": 2, "leak_rate": 1 }
},
"user_limits": {},
"ip_limits": {}
},
"requests": [
{ "context": {"tenant_id": "tenant123", "user_id": "u", "ip": "2.2.2.2"}, "timestamp": 0 },
{ "context": {"tenant_id": "tenant123", "user_id": "u", "ip": "2.2.2.2"}, "timestamp": 0 },
{ "context": {"tenant_id": "tenant123", "user_id": "u", "ip": "2.2.2.2"}, "timestamp": 0 },
{ "context": {"tenant_id": "tenant123", "user_id": "u", "ip": "2.2.2.2"}, "timestamp": 1 }
]
}

Output

[true, true, false, true]

Example 3 — Sliding Window Log (Global Scope)

Input

{
"config": {
"strategy": "sliding_window_log",
"global_limit": { "window_size": 10, "max_requests": 2 },
"tenant_limits": {},
"user_limits": {},
"ip_limits": {}
},
"requests": [
{ "context": {"tenant_id": "A", "user_id": "A", "ip": "3.3.3.3"}, "timestamp": 0 },
{ "context": {"tenant_id": "A", "user_id": "A", "ip": "3.3.3.3"}, "timestamp": 1 },
{ "context": {"tenant_id": "A", "user_id": "A", "ip": "3.3.3.3"}, "timestamp": 2 },
{ "context": {"tenant_id": "A", "user_id": "A", "ip": "3.3.3.3"}, "timestamp": 11 }
]
}

Output

[true, true, false, true]
