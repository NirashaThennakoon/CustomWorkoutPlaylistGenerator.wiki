# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*


<style>
table {
  width: 100%;
  border-collapse: collapse;
}

table, th, td {
  border: 1px solid black;
}

th, td {
  padding: 8px;
  text-align: left;
}
</style>

<table>
  <tr>
    <th>Resource Name</th>
    <th width="80%">Resource Description</th>
    <th>Resource URL</th>
    <th>Supported Methods</th>
    <th>Implemented</th>
  </tr>
  <tr>
    <td>UserRegistrationResource</td>
    <td>ted : f efe  ef /ef efe egef eg geg egge g egegegeg /geg egegegegegeeg</td>
    <td>/user/register</td>
    <td>POST</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>UserRegistrationResource</td>
    <td>This endpoint serves as the entry point for user registration within the system. Users can register by providing essential details such as email, password, height, weight, and user type. Upon successful registration, the endpoint generates an API key for the user, facilitating future authentication and authorization processes.</td>
    <td>/user/register</td>
    <td>POST</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>UserLoginResource</td>
    <td>This endpoint allows users to authenticate themselves and obtain access to the system by providing their email and password. Upon successful authentication, the endpoint returns an access token that grants the user access to protected resources within the system.</td>
    <td>/user/login</td>
    <td>POST</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>UserResource</td>
    <td>This endpoint provides access to user-specific data, allowing clients to retrieve and modify user information based on the provided user ID. Access to this endpoint is restricted, with only administrators having permission to perform deletions.</td>
    <td>/user/&lt;int:user_id&gt;</td>
    <td>GET, PUT, DELETE</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>ApiKeyUpdateResource</td>
    <td>This endpoint enables administrators to update the API key associated with a specific user. By invoking this endpoint, administrators can generate a new API key for the user, effectively replacing the existing one. This functionality is required for maintaining the security and integrity of the system's authentication mechanism.</td>
    <td>/user/update_api_key/&lt;int:user_id&gt;</td>
    <td>PUT</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>SongResource</td>
    <td>This endpoint provides access to individual songs within the system. It allows clients to retrieve information about a specific song identified by its unique song_id, admins to update the existing information of the song, or delete the song from the database.</td>
    <td>/song/&lt;song_id&gt;/</td>
    <td>GET, PUT, DELETE</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>SongListResource</td>
    <td>This endpoint enables clients to interact with a list of songs. It supports retrieving a list of all songs available in the system and adding a new song to the collection.</td>
    <td>/song</td>
    <td>GET, POST</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>PlaylistResource</td>
    <td>This endpoint provides access to a specific playlist within the system. Users can update the order of songs in the playlist, retrieve details of the playlist, including its duration and the list of songs it contains. Additionally, administrators have the privilege to delete the playlist altogether.</td>
    <td>/playlist/&lt;playlist_id&gt;</td>
    <td>GET, PUT, DELETE</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>CreatePlaylistResource</td>
    <td>This endpoint facilitates the creation of a new playlist based on provided workout IDs. It generates a playlist name and selects songs for the playlist based on workout details such as duration and intensity. Upon successful creation, it returns the ID of the newly created playlist.</td>
    <td>/playlist/</td>
    <td>POST</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>WorkoutResource</td>
    <td>This endpoint provides access to individual workouts within the system. Users can retrieve details of a specific workout identified by its unique ID, update its information (such as name, duration, intensity, equipment, and type). Access to these operations is restricted, with only administrators having permission to perform modifications or deletions of workouts.</td>
    <td>/workout/&lt;workout_id&gt;</td>
    <td>GET, PUT, DELETE</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>WorkoutsResource</td>
    <td>This endpoint serves as a collection resource for workouts, allowing users to retrieve a list of all workouts available in the system. Users can browse through existing workouts to choose suitable options for their fitness routines, while administrators have the privilege to add new workouts to expand the collection.</td>
    <td>/workout</td>
    <td>GET, POST</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>WorkoutPlanResource</td>
    <td>This endpoint provides access to individual workout plans within the system. Users can retrieve details of a specific workout plan identified by its unique ID, update its information (such as plan name, duration, and associated playlist), or delete their own workout plan from the system.</td>
    <td>/workoutPlan/&lt;workout_plan_id&gt;</td>
    <td>GET, PUT, DELETE</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>WorkoutPlanAddingResource</td>
    <td>This endpoint facilitates the creation of a new workout plan by users. It allows users to specify a plan name and a list of workout IDs to include in the plan. Upon receiving the input, the system generates a playlist based on the provided workouts and associates it with the newly created workout plan. It returns the ID of the created workout plan upon successful creation.</td>
    <td>/workoutPlan</td>
    <td>POST</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>WorkoutPlanItemResource</td>
    <td>This endpoint provides access to the items included in a specific workout plan. Users can retrieve the list of workout items associated with a workout plan identified by its unique ID. This resource is useful for users to view the details of workouts included in their plans.</td>
    <td>/workoutPlanItem/&lt;workout_plan_id&gt;</td>
    <td>GET</td>
    <td>Yes</td>
  </tr>
</table>


<!-- | Resource Name| Resource URL| Resource Description | Supported Methods | Implemented |
|-|-|---|-|-|
| UserRegistrationResource  | /user/register| This endpoint serves as the entry point for user registration within the system. Users can register by providing essential details such as email, password, height, weight, and user type. Upon successful registration, the endpoint generates an API key for the user, facilitating future authentication and authorization processes. | POST| Yes| 
| UserLoginResource | /user/login | This endpoint allows users to authenticate themselves and obtain access to the system by providing their email and password. Upon successful authentication, the endpoint returns an access token that grants the user access to protected resources within the system.| POST| Yes|
| UserResource| /user/<int:user_id>| This endpoint provides access to user-specific data, allowing clients to retrieve and modify user information based on the provided user ID. Access to this endpoint is restricted, with only administrators having permission to perform deletions.| GET, PUT, DELETE | Yes|
| ApiKeyUpdateResource| /user/update_api_key/<int:user_id> | This endpoint enables administrators to update the API key associated with a specific user. By invoking this endpoint, administrators can generate a new API key for the user, effectively replacing the existing one. This functionality is required for maintaining the security and integrity of the system's authentication mechanism. | PUT | Yes|
| SongResource| /song/<song_id>/| This endpoint provides access to individual songs within the system. It allows clients to retrieve information about a specific song identified by its unique song_id, admins to update the existing information of the song, or delete the song from the database. | GET, PUT, DELETE | Yes|
| SongListResource | /song | This endpoint enables clients to interact with a list of songs. It supports retrieving a list of all songs available in the system and adding a new song to the collection.|GET, POST|Yes|
| PlaylistResource| /playlist/<playlist_id>| This endpoint provides access to a specific playlist within the system. Users can update the order of songs in the playlist, retrieve details of the playlist, including its duration and the list of songs it contains. Additionally, administrators have the privilege to delete the playlist altogether.| GET, PUT, DELETE |Yes|
| CreatePlaylistResource| /playlist/| This endpoint facilitates the creation of a new playlist based on provided workout IDs. It generates a playlist name and selects songs for the playlist based on workout details such as duration and intensity. Upon successful creation, it returns the ID of the newly created playlist. |POST|Yes|
| WorkoutResource| /workout/<workout_id>| This endpoint provides access to individual workouts within the system. Users can retrieve details of a specific workout identified by its unique ID, update its information (such as name, duration, intensity, equipment, and type). Access to these operations is restricted, with only administrators having permission to perform modifications or deletions of workouts. | GET, PUT, DELETE | Yes|
| WorkoutsResource| /workout| This endpoint serves as a collection resource for workouts, allowing users to retrieve a list of all workouts available in the system. Users can browse through existing workouts to choose suitable options for their fitness routines, while administrators have the privilege to add new workouts to expand the collection.| GET, POST| Yes|
| WorkoutPlanResource |/workoutPlan/<workout_plan_id> |This endpoint provides access to individual workout plans within the system. Users can retrieve details of a specific workout plan identified by its unique ID, update its information (such as plan name, duration, and associated playlist), or delete their own workout plan from the system.|GET, PUT, DELETE| Yes|
| WorkoutPlanAddingResource |/workoutPlan| This endpoint facilitates the creation of a new workout plan by users. It allows users to specify a plan name and a list of workout IDs to include in the plan. Upon receiving the input, the system generates a playlist based on the provided workouts and associates it with the newly created workout plan. It returns the ID of the created workout plan upon successful creation. |POST|Yes|
|WorkoutPlanItemResource| /workoutPlanItem/<workout_plan_id> | This endpoint provides access to the items included in a specific workout plan. Users can retrieve the list of workout items associated with a workout plan identified by its unique ID. This resource is useful for users to view the details of workouts included in their plans.|GET|Yes| -->

![qq](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/93178af8-51b6-4b5b-9c7a-c927c4f86c56)
![444](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/da04caa8-b4b9-4354-85f0-f8e3e12442e1)
![222](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/92863a1e-cbe9-40c2-b731-6e02c3f56ea4)
![333](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/b11c0e4f-e1df-4948-84ac-1f1f2bab4cc6)

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
**During the functional testing phase, several critical errors were identified and promptly addressed, highliting the importance of functional testing in ensuring the reliability and integrity of the API.**

🔷**Intensity Validation:** One significant issue uncovered during testing was the absence of intensity validation when updating workouts via the PUT method. While intensity validation was correctly implemented during workout creation, its omission during updates posed a risk of data corruption. Rectifying this oversight was crucial to maintaining data consistency and accuracy within the system.

🔷**Missing Schema Validation for User Updates:** Another noteworthy finding was the absence of schema validation for user updates (PUT method). This gap meant that updates to user data were not being adequately validated, potentially leading to the ingestion of invalid or malformed data. Implementing schema validation in this context was essential to safeguarding data integrity and ensuring that only valid inputs were accepted.

🔷**Incorrect Response Status Codes:** Additionally, functional testing revealed instances where incorrect HTTP response status codes were being returned by certain endpoints. For example, the HTTP PUT method was erroneously returning a status code of 200 instead of the expected 201 for successful updates. Correcting these mismatches ensured consistency and adherence to HTTP standards, enhancing the overall reliability and usability of our API.

Through these testing experiences, insights were gained into the importance of thorough testing practices and the critical role they play in identifying and fixing potential issues before they impact users. 

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

:pencil2: *Write your text here*

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

In the application, there are seven resources that use URL parameters to fetch relevant data from the database. To validate requests from the outer layer before entering to the resource, following URL validators are used here. 

🔵 WorkoutConverter - "```/workout/<workout:workout>/"```

This converter is responsible for workout and it will get the incoming workout ID from the request and pass through the converter to fetch the requesting workout object. If not found, it will raise the error with 404 error code.

🔵 WorkoutPlanConverter - "```/workoutPlan/<workoutPlan:workoutPlan>```"

This converter is responsible for workout plans and it will get the incoming workout plan ID from the request and pass through the converter to identify the availability of the requesting workout plan. If not found, it will raise the error with 404 error code.

🔵 WorkoutPlanItemResource - "```/workoutPlanItem/<workout_plan_id>```"

Since this resource only uses the fetch request inside one GET request, we did not integrate the URL validator explicitly for this resource.


🔵 SongConverter - “```/song/<song:song>/```”

This converter is responsible for individual songs and it will get the incoming song ID from the request and pass through the SongConverter to identify the availability of the requesting song. If not found, it will raise the error with 404 error code.

🔵 PlaylistConverter - “```/playlist/<playlist:playlist>/```”

This converter is responsible for playlists and it will get the incoming playlist ID from the request and pass through the PlaylistConverter to identify the availability of the requesting playlist. If not found, it will raise the error with 404 error code.

🔵 UserConverter - “```/user/<user:user>”, “/user/update_api_key/<user:user>```”

Both of these resources use the same user converter that is responsible for users and it will get the incoming user ID from the request and pass through the UserConverter to identify the availability of the requesting user. If not found, it will raise the error with 404 error code.


---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

#### User Schema Validation:
The validation was added for all incoming data including "email", "password", "height", "weight", "user_type", and follows are the strict data types for those:

- email: string
- password: string
- height: number
- weight: number
- user_type: string

When a user logs in, their details will be validated by generating a copy of the schema within the user resource with fewer properties and validation will only be performed on the "email: string" and "password: string" fields.

#### Workout Schema Validation:
The validation was added for all incoming data including "workout_name", "duration", "workout_intensity", "equipment", "workout_type", and follows are the strict data types for those:

- workout_name: string
- duration: number
- workout_intensity: string
- equipment: string
- workout_type: string

#### WorkoutPlan Schema Validation:
The validation was added for all incoming data including "plan_name", "duration", and follows are the strict data types for those:

- plan_name: string
- duration: number

#### Playlist Schema Validation:
The validation was added for all incoming data including "playlist_name", "playlist_duration", and follows are the strict data types for those:

- playlist_name: string
- playlist_duration: number

#### Song Schema Validation:
The validation was added for all incoming data including "song_name", "song_artist", "song_genre", "song_duration", and follows are the strict data types for those:

- song_name: string
- song_artist: string
- song_genre: string
- song_duration: number

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

🔷Get /api/song/<song_id>/: SongResource - To retrieve details of a single song.
Caching the details of a single song by its ID is beneficial, as song details typically remain static over short periods. By caching this endpoint, we reduce the need for repetitive database queries, enhancing response times. To prevent data from becoming outdated, the post, update, and delete functions include code to clear the cache manually. Additionally, an expiry time of 1 minute is set due to the above mentioned static nature.

🔷Get /api/song/: SongListResource - To retrieve a list of all songs.
This resource exposes all songs and is intended for use in the application when creating workout plans and selecting songs from a fetched list. Due to the static nature of songs over time, this cache will also expire after 1 minute. However, to maintain an updated cache, the current cache will be cleared with post, put, and delete methods.

🔷Get /api/playlist/<playlist_id>/: PlaylistResource - To retrieve a playlist by ID.
This endpoint exposes and caches individual playlists by ID, also with a 1-minute cache expiry time. Similar to SongResources, manual cache clearance will occur with post, put, and delete functions related to playlists to ensure the cache's updated status.

🔷Get  /api/user/<int:user_id> : UserResource - To retrieve user details by ID
This resource is used to fetch and cache user details by the user’s ID, with caching enabled for this endpoint. Manual cache clearance of this resource occurs only when a user record is updated or deleted. The cache expiry time is also set to 1 minute for this resource.

🔷Get /api/workout/<workout_id>/ : WorkoutResource - To retrieve a workout by ID
This resource is used to retrieve individual workouts by ID and cache them. Due to their infrequent changes, the expiry time is set to 1 minute, and the cache will be manually cleared with workout creation, update, or deletion functions.

🔷Get /api/workout/ : WorkoutsResource - To retrieve a list of all workouts
When creating a workout plan, this endpoint is used to fetch data and list all workouts, caching the data in the process. This resource also has a cache expiry time of 1 minute, and manual cache clearance will occur with individual workout update, creation, or deletion functions.

🔷Get /api/workoutPlan/<workout_plan_id>/ : WorkoutPlanResource - To retrieve a workout plan by ID
This resource is used to retrieve a workout plan using the respective ID and cache it. Similar to other resources, it has a 1-minute expiry time, and manual cache clearance will occur with workout plan update and delete functionalities.

🔷Get /api/workoutPlanItem/<workout_plan_id> WorkoutPlanItemResource - To retrieve all workouts for a plan 
This endpoint is used to list all individual workouts included in a workout plan and cache that data. It also has a 1-minute expiry time, and manual cache clearance will occur with workout plan post, update, and delete functionalities.


---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*
| Resource                                                | Requirement                                                   | Authorization                                                                                   | Reasoning                                                                                                                               |
|---------------------------------------------------------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| 🔶Workout Resource (/workout/<workout_id>)               | Only administrators should be able to access, modify, or delete workout information.                                     | Check if the user associated with the API key has admin privileges. If not, deny access.        | Workout information may contain sensitive data or require administrative privileges for modification or deletion.                    |
| 🔶Workouts Resource (/workout)                           | Any authenticated user should be able to access a list of workouts.                                                        | No specific authorization requirement; accessible to all authenticated users.                    | Workouts are typically publicly available and do not require special privileges to access.                                            |
| 🔶Workout Plan Resource (/workoutPlan/<workout_plan_id>) | Only administrators should be able to access, modify, or delete workout plan information.                                 | Same as the Workout Resource.                                                                   | Workout plans may contain personalized or sensitive information and require administrative privileges for modification or deletion. |
| 🔶Workout Plan Adding Resource (/workoutPlan)            | Only administrators should be able to create workout plans.                                                               | Same as the Workout Resource.                                                                   | Creating workout plans involves creating playlists and associating workouts, which should be restricted to administrators.          |
| 🔶Workout Plan Item Resource (/workoutPlanItem/<workout_plan_id>) | Any authenticated user should be able to access a list of workout plan items.                                          | No specific authorization requirement; accessible to all authenticated users.                    | Similar to Workouts Resource, workout plan items may be publicly accessible.                                                         |
| 🔶Songs Resource (/song/<song_id> and /song/)           | - Songs should be accessible to all authenticated users.                                                                  | - No specific authorization required; accessible to all authenticated users.                     | - Songs are typically publicly available and do not contain sensitive information.                                                     |
|                                                        | - Modification or deletion of songs should be restricted to administrators.                                                | - Check if the user associated with the API key has admin privileges. If not, deny access.      | - Song modification or deletion may affect the overall content of the application and should be restricted to authorized personnel. |
|                                                        | - Song creation should be restricted to administrators.                                                                  | - Same as write access; restricted to admin users.                                               | - Adding new songs may require access to sensitive data or resources and should be limited to authorized users.                     |
| 🔶Playlists Resource (/playlist/<playlist_id> and /playlist/) | - Playlists should be accessible to all authenticated users.                                                           | - No specific authorization required; accessible to all authenticated users.                    | - Playlists are often publicly available and do not typically contain sensitive information.                                          |
|                                                            | - Modification or deletion of playlists should be restricted to administrators.                                           | - Check if the user associated with the API key has admin privileges. If not, deny access.      | - Changing or removing playlists may impact user experience or content organization and should be restricted to authorized personnel. |
|                                                            | - Playlist creation should be restricted to administrators.                                                              | - Same as write access; restricted to admin users.                                               | - Creating playlists involves managing content and resources, which should be limited to authorized users.                        |
| 🔶Users Resource (/user/<user_id>)                         | - User information should be accessible to authenticated users.                                                          | - No specific authorization required; accessible to all authenticated users.                    | - User information may be necessary for various parts of the application and should be available to authenticated users.           |
|                                                            | - Modification or deletion of user information should be restricted to administrators.                                      | - Check if the user associated with the API key has admin privileges. If not, deny access.      | - User data management should be restricted to authorized personnel to maintain data integrity and security.                       |
| 🔶API Key Update Resource (/user/update_api_key/<user_id>) | - Updating API keys should be restricted to administrators.                                                             | - Check if the user associated with the API key has admin privileges. If not, deny access.      | - API key management is critical for application security and should be limited to authorized personnel to prevent misuse or unauthorized access. |

| 🔶**Additional Information** | |
|------------------------------|--------------------------------------|
| **Admin API Keys**           | Generated during user registration for administrators or manually by the system administrator. Admin API keys should be securely distributed to authorized administrators through a secure channel (e.g., email, secure messaging). |
| **User API Keys**            | Generated during user registration for regular users. Users should be provided their API keys securely upon successful registration, typically through a secure login process or email communication. |
| **API Key Revocation and Renewal** | Implement functionality to revoke and renew API keys as needed. Admins should be able to revoke API keys for security reasons, and users should have the ability to request new keys if needed (e.g., if the key is compromised). |
| **API Key Management Interface** | Provide an interface for administrators to manage API keys. This interface should be accessible only to authorized administrators and should follow security best practices to prevent unauthorized access. |




---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 


