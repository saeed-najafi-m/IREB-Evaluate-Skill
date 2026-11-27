# Workshop Transcription: Beyond micro services: Event-driven patterns for modern applications

This transcription covers 1 image.

## IMG 1: whiteboard.jpg

#### Group 1 (top left)

- N 1: *(drawing of a truck with an arrow on its load area, blue, no text)*

#### Group 2 (top center)

*(red elements, except N 5 and N 6, which are green)*

- N 2: Sqs
- N 3: Shipping Update
- N 4: *(database cylinder)* Dynamo History
- N 5: *(stream symbol, green)* Dyna [?] stream
- N 6: *(pipes symbol, green)* Pipes EB
- N 7: EB Bus
- N 8: SNS
- N 9: Lambda
- N 10: *(stick figure of a person, red, no text, not connected)*

#### Group 3 (bottom)

*(black elements)*

- N 11: Web
- N 12: Mobile
- N 13: Kiosk
- N 14: API Gateway
- N 15: Order Mgmt
- N 16: *(database cylinder, no text)*
- N 17: Inventory
- N 18: Payments
- N 19: Loyalty

#### Req

*(blue, framed area at top right)*

- Faster time to Market [?]
- minimal change/No DT [?]
- Cloud native
- loosely-coupled
- Fault tolerance

#### Schema

*(red, framed area at bottom right, heading underlined)*

- order_num
- carrier
- shipping num
- date
- status

Connections

- N 1 → N 14 *(red)*
- N 14 → N 2 *(red)*
- N 2 → N 3
- N 3 → N 4
- N 4 → N 5 *(line without arrowhead)*
- N 5 → N 6 *(line without arrowhead)*
- N 6 → N 7 *(line without arrowhead)*
- N 7 → N 8 *(line without arrowhead)*
- N 7 → N 9 *(line without arrowhead)*
- N 11 → N 14
- N 12 → N 14
- N 13 → N 14
- N 14 → N 15
- N 15 → N 16
- N 15 → N 17
- N 15 → N 18
- N 15 → N 19
