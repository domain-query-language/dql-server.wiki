
Error reporting is important and should be consistent, especially if you are taking an API first approach to design. As such, we've worked out the following plan for our API and how it will work and return errors.

## Types of errors and their response codes

1. Access validation
	Check they have an access token (that's valid) and the right claims to access the specified resource
	401 for missing or expired token
	403 for invalid claims

2. Input validation/Command validation
	The payload sent by the user to the endpoint, this validates the datastructure and ensures it is valid
	400 if the payload is invalid
	422 if the JSON cannot be turned into a VO, report the errors as the tree structure

3. Application command errors
	This should never happen, business rules haven't been broken, something that shouldn't have gone wrong has gone wrong
	500 for all of this
		Return a strack trace in the HTTP response if the request was made to develop or staging

4. API throttling
	Easy to enable (built into Lumen/Laravel)
	429 for this

5. Domain Errors
	These are broken invariants in the aggregate
	Should be reported to the user in a human readable format
	422 for broken invariants

6. Every other error
	Errors in VOS not made by the controller
	MySQL errors
	Etc. . . . 
	500

## Response shape

This is shape we plan to use for returning errors

    {
      "error": {
        "errors": [
          {
            "type": "invalid-value",
            "attribute": "quote_id",
            "messages": ["This attribute is required and is missing"]
          },
          {
            "type": "invalid-value",
            "attribute": "quote.item.id",
            "messages": ["\"warewr\" must validate against \"/([a-f\\\\d]{8}(-[a-f\\\\d]{4}){3}-[a-f\\\\d]{12}?)/i\""]
          }
        ],
        "code": 422,
        "message": "Invalid object"
      }
    }


## Implementation notes

We will create specific types of Exceptions that are used to report these errors.
We'll make the error handler look at the error it has received, depending on the type it will respond in the various ways it should.

1. Access validation
TokenException
ClaimsException

2. Input validation/Command validation
ValidationException

5. Domain Errors
InvariantException (Already exists)

The valueobjects library currently reports errors, but we only want these printed under specific circumstances, ie. The error was a result of deserializing the command payload. To enable this, we can override the deserializer that is injected at the controller level, and make it convert the VO lib error into the specific one that we want the error handler to report.

