1. Clone the [client side repo](https://github.com/osama2kabdullah/travel-guru-client) and this [server side repo](https://github.com/osama2kabdullah/travel-guru-server)
2. Install the dependencies by running `npm install` in the root directory.
3. Configure the environment variables by creating a `.env` file in the root directory.

4. The required environment variables for client side:
      * `REACT_APP_apiKey`
      * `REACT_APP_authDomain`
      * `REACT_APP_projectId`
      * `REACT_APP_storageBucket`
      * `REACT_APP_messagingSenderId`
      * `REACT_APP_appId`

_Note: In the above all secret key provided from your firebase app. no worry about it._

5. and server side:
      * `TRAVEL_ADMIN_NAME`: MongoDB URI <admin_name>
      * `STRIPE_KEY`: stripe secret key for connect with stripe
      * `JSON_TOKEN`: JSON token for secure user authentication
      * `DATABASE_PASS_KEY`: MongoDB database key for connect with Database

6. Run the application with the `npm start` command.
7. Visit the application in your web browser at `http://localhost:3000`.
8. Use the application to [describe the main use cases of your application].
