## Callbacks Handler



## Events

Events available in this group. Subscribe to receive webhook notifications when these events occur.

| Name | Description |
|  --- | --- |
| [completion](../../../doc/events/callbacks/callbacks/completion.md) | Called upon completion of the Hosted Payment Page (HPP).<br><br>Will send a server-to-server response with the ultimate result and information about the payments that happened. |

## SDK Usage Example

```python
from flask import (
    Flask,
    Response,
    request,
)

from cellpointapi.events.callbacks.callbacks_handler import (
    CallbacksHandler,
)
from cellpointapi.events.unknown_event import (
    UnknownEvent,
)
from cellpointapi.models.order_payment_summary import (
    OrderPaymentSummary,
)
from cellpointapi.utilities.request_adapter import (
    to_core_request,
)

app = Flask(__name__)

@app.route("/callbacks", methods=[
    "POST",
])
def Callbacks():
    # Step 1: Convert the incoming request using to_core_request (Django/Flask)
    #         or await to_core_request_async (FastAPI).
    core_req = to_core_request(request)

    # Step 2: Parse the request into a typed event.
    event = CallbacksHandler.parse_event(core_req)

    # Step 3: Pattern match on the event type and handle it.
    if isinstance(event, OrderPaymentSummary):
        print("completion received")
        # TODO: add handling logic
    elif isinstance(event, UnknownEvent):
        print("Unknown event")
        # TODO: add unknown event handling

    # Step 4: Return 200 OK to acknowledge receipt (adjust with other codes if needed).
    return Response(status=200)
```

