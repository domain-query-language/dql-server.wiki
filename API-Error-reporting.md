
Error reporting is important and should be consistent, especially if you are taking an API first approach to design. As such, we've worked out the following plan for our API and how it will work and return errors.

## Types of errors and their response codes

1. Access validation
	Check they have an access token (that's valid) and the right claims to access the specified resource
	401 for missing or expired token
	403 for invalid claims

2. Input validation/Command validation
	The payload sent by the user to the endpoint, this validates the data-structure and ensures it is valid
	400: if it can't understand your request (tokenizing/parsing error) 
	422: if the request is valid, but the values fail their checks (eg. empty database name)

3. API throttling
	If we receive too many commands with dodgy credentials from the same IP, it's probably an attack and we should protected against it
	429: Once they're over the limit, start returning this for a specific time period

4. Domain Errors
	These are broken invariants in the aggregate
	Should be reported to the user in a human readable format
	422: for broken invariants

5. Every other error
	Errors in VOS not made by the adapter, infrastructure failures, etc . . . 
	500: Don't give any details, this means something went wrong with DQL that shouldn't

## Response shape

This is shape we plan to use for returning errors
Based on this standard: http://jsonapi.org/format/#errors
```
    {
      "error": {
        "errors": [
          {
            "type": "invalid-value",
            "attribute": "name",
            "messages": ["Name cannot be blank"]
          },
          {
            "type": "invalid-value",
            "attribute": "aggregateId",
            "messages": ["\"1234\" must validate against \"/([a-f\\\\d]{8}(-[a-f\\\\d]{4}){3}-[a-f\\\\d]{12}?)/i\""]
          }
        ],
        "code": 422,
        "message": "Invalid object"
      }
    }
```

## Implementation notes

We will create specific types of Errors that are used to report these errors.

1. Access validation
- TokenError
- ClaimsError

2. Input validation/Command validation
- ValidationError
 - UnexpectedTokenError: "Error at char 5, expected [identifier], got [with] instead"
 - UnexpectedTokenValueError: ""Error at char 12, expected 'database', got 'hammocks' instead"

3. Domain Errors
- InvariantError

Each error will have an "Error" method, so that it can be passed around as a generic "error" interface.
The string returned by "Error" may not be the error message returned in the JSON, but in most cases we should strive to make them the same. The logic being, if the error message isn't useful in the API, then it's probably not useful at all.

Each error's attributes should be public, incase we want to print the error differently in different contexts.