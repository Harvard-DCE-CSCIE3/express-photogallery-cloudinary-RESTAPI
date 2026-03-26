## REST API build in class:
 >> starts with a copy of the Express CRUD with MongoDB and Cloudinary example, and adds a REST API and a data service module to abstract the database operations away from the routing modules.

Cloudinary can also be a good choice if your application handles other file types, such as documents. 

### Running the Application
 
- clone project to your local workspace
- run `npm install` to install dependencies
- insert your cloudinary credentials in a .env file in the root of the project 
    - You'll need to add values for CLOUD_NAME, CLOUDINARY_API_KEY, and CLOUDINARY_API_SECRET
- insert your mongodb credentials in the .env file as well, as DB_USER and DB_PWD. You may have to update the connection string in app.js to match your cluster and database name as well. (We ought to move the whole connection string into .env, really.) 
- run `npm start` or `npm run start-dev` to start the application

### Testing your REST API using the browser
- You must test your APIs using the browser to ensure that CORS headers are set correctly and that the API is accessible from a different origin (e.g. if the API is running on localhost:3000 and the client is served from a different port or domain).
- To test:
    - Start the server as detailed above
    - Modify the `/public/javascripts/api-calls.js` file to set the baseURL variable to the correct URL for your API (e.g. http://localhost:3000), and modify the code so that the data fields and the endpoints match your implementation
    - Go to the /public directory at the command prompt, and run `npx http-server` to serve the static files in that directory (including index.html) at a different port (e.g. localhost:8080)
    - Open the browser to localhost:8080 and open the developer console to see the results of the API calls being made from the client-side JavaScript in public/javascripts/api-calls.js. You should see the results of the API calls in the console, and you can also inspect the network requests to see the details of the requests and responses.

## Steps we took to add REST API and data service module to this application (for more details, consult the course materials in Canvas):
- create a new router module in routes/api/api-photos.js to handle REST API requests for
    - GET /api/photos/ to list all photos
    - GET /api/photos/:id to get a single photo by id
    - POST /api/photos/ to create a new photo
    - PUT /api/photos/:id to update an existing photo by id
    - DELETE /api/photos/:id to delete a photo by id

- in app.js, mount the new router at /api/photos
- in app.js, `app.use(express.json())` to parse JSON request bodies for the API routes
- create a new data service module in services/photoService.js to abstract the database operations away from the routing modules
    - this module will export functions for each of the CRUD operations (list, getById, create, update, delete) that interact with the photoModel to perform the necessary database operations
    - in the API router module, import the photoService and use its functions to handle the database interactions for each route handler, rather than interacting with the photoModel directly in the route handlers
    - update the HTML template routes to use the data service module as well, so that all database interactions are abstracted away from the routing modules and handled through the data service layer
- Add CORS headers to the API router to allow browser-based clients to make requests to the API from a different origin (e.g. if the API is running on localhost:3000 and the client is served from a different port or domain). This can be done by adding a middleware function to the API router that sets the appropriate CORS headers on the response object.
- Handle preflights by setting appropriate headers and sending a response to OPTIONS requests to the API endpoints. 


## Steps we took to add cloudinary storage to this application (for more details, consult the course materials in Canvas):
- create an account on cloudinary.com and get your API credentials
- install cloudinary npm package in project
- set .env variables for cloudinary credentials
- add cloudinary configuration to the app.js
- update photo upload POST route to upload to cloudinary instead of local filesystem 
    - set multer to use MemoryStorage rather than DiskStorage so that uploaded file is available in req.file.buffer (rather than saving to disk)
    - change Schema in photoModel to remove `filename` field - there is no filename since we are not saving to the local filesystem
    - in POST route, after multer processes the file, call cloudinary.uploader.upload_stream to upload the req.file.buffer to cloudinary
    - in the callback for upload_stream, save the photo record to the database, using `secure_url` from cloudinary's response as the `imageUrl` in the database, and then redirect to gallery page
        - In a more complete implementation, we'd want to store additional metadata from the cloudinary response, such as the `asset_id` or `public_id`, so that we can manage the photos in cloudinary (e.g. delete them when the photo is deleted from our database, create alternate sizes and formats, etc). Some subset of the fields returned by Cloudinary upon uploading a file (listed below) could be added to the photo Schema for this purpose.
        ```javascript
            {
            asset_id: 'a56a4eb3eedcb6bac87a342341776067',
            public_id: 'n9jscmlxcjkhyyfnv2zn',
            version: 1773427656,
            version_id: '4d6ecf540d65fe3641ba8b8c6cf54473',
            signature: 'f6d4e59812d4a1620bdd5c4849dd0c77f7808e12',
            width: 4032,
            height: 3024,
            format: 'jpg',
            resource_type: 'image',
            created_at: '2026-03-13T18:47:36Z',
            tags: [],
            bytes: 1887185,
            type: 'upload',
            etag: 'c6665e82b335f9b0f8b8f57fdec67570',
            placeholder: false,
            url: 'http://res.cloudinary.com/du8ksou8p/image/upload/v1773427656/n9jscmlxcjkhyyfnv2zn.jpg',
            secure_url: 'https://res.cloudinary.com/du8ksou8p/image/upload/v1773427656/n9jscmlxcjkhyyfnv2zn.jpg',
            asset_folder: '',
            display_name: 'n9jscmlxcjkhyyfnv2zn',
            original_filename: 'file',
            }
        ```

