

How I built it step by step

1- I set up the project with Maven and added rest-assured, testng, hamcrest, jackson-databind, and allure-testng dependencies.

2- I modeled the payloads as POJOs (booking, bookingdates) so I can serialize/deserialize cleanly instead of hard-coding JSON.

3- I created a small data builder (Data.Body()) to generate request bodies consistently for Create/Update/Patch.

4- I wrote the auth test: POST /auth to get the token, and I stored it in a class field to reuse across tests.

5- I implemented Create Booking: POST /booking with my POJO body, then I extracted bookingid using JsonPath for chaining.

6- I fetched the booking by ID: GET /booking/{id} and I used the proper Accept: application/json header to avoid 405/418 issues.

7- I updated a booking (PUT): I sent the token as a Cookie (token=<value>) + Content-Type: application/json, and I asserted 200.

8- I partially updated (PATCH): I passed only the changed fields (e.g., firstname/lastname) with the token cookie.

9- I searched by name: GET /booking?firstname=&lastname= and I validated that the returned list contains my created bookingid.

10- I deleted the booking: DELETE /booking/{id} with the token cookie. This API returns 201 "Created" on delete, so I verified what the API actually returns.

11- I chained tests with TestNG: I used dependsOnMethods so the flow is auth → create → get → update/patch → search → delete, and I kept shared state in class fields.

12- I kept Postman & cURL handy: I verified each endpoint in Postman/Newman first, I copied cURL as a quick reference, then I mirrored it in Rest Assured.

13- I added Allure reporting: I ran with Maven, I generated Allure results, and I viewed a clean dashboard for steps, logs, and history.
