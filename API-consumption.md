# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2: *Write here your application description*
```
  ____          _                   __        __         _               _        
 / ___|   _ ___| |_ ___  _ __ ___   \ \      / /__  _ __| | _____  _   _| |_      
| |  | | | / __| __/ _ \| '_ ` _ \   \ \ /\ / / _ \| '__| |/ / _ \| | | | __|     
| |__| |_| \__ \ || (_) | | | | | |   \ V  V / (_) | |  |   < (_) | |_| | |_      
 \____\__,_|___/\__\___/|_| |_| |_| ___\_/\_/ \___/|_|  |_|\_\___/ \__,_|\__|     
|  _ \| | __ _ _   _| (_)___| |_   / ___| ___ _ __   ___ _ __ __ _| |_ ___  _ __  
| |_) | |/ _` | | | | | / __| __| | |  _ / _ \ '_ \ / _ \ '__/ _` | __/ _ \| '__| 
|  __/| | (_| | |_| | | \__ \ |_  | |_| |  __/ | | |  __/ | | (_| | || (_) | |    
|_|   |_|\__,_|\__, |_|_|___/\__|  \____|\___|_| |_|\___|_|  \__,_|\__\___/|_|    
               |___/                                                                
```
Custom workout playlist generator provides the user with the ability to generate a song playlist based on their workout routine and workout plan automatically. Playing music while working out is a very common habit of humans. But it takes considerable amount of time to create a playlist to fit the timing and space. This is where the Custom workout playlist generator provide an easy ay if generating a playlist with a click without a hassle. 

## Functionality and the RESTful API
### User Management: 
Users can register and log in to the application to access features. 
### Workout Management:
- Users can view individual workouts and workout items. access collections of workouts 
- Administrators can create, update, and delete workouts through appropriate API endpoints.
- The API provides controls for managing workouts, (GET, PUT, POST, and DELETE methods)
### Workout Plan Management:
- Users can manage workout plans, including creation, updating, and deletion.
- Workout plans consist of a collection of workouts tailored to specific fitness goals or routines.
- The API offers endpoints for handling workout plans, allowing users to access, create, update, and delete plans.

### Song and Playlist Management:
- Users can manage songs and playlists associated with their workout sessions.
- The API provides endpoints for managing songs, playlists, and their relationships, enabling users to create, update, and delete them as needed.
- Administrators can create, update, and delete songs through appropriate API endpoints.

### User Authentication and Authorization:
- The application requires user authentication via email and password.
- Authentication middleware ensures that only authorized users can access certain endpoints and functionalities.
- API key validation ensures secure access to the application's resources.



---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---
### References ###
Follwing repo has been reffered when implemeting the application.
https://github.com/enkwolf/pwp-course-sensorhub-api-example/blob/master/sensorhub/static/admin.js

:pencil2: 
![use case diagram](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/f4e54be7-b50b-4947-ad10-ef61bc163566)

There are two main users, Admin and Standard user. Each of the user type can perform various actions based on the user type. 

| Use Case            | API Resource                |
|---------------------|-----------------------------|
| Register            | User Registration           |
| Login               | User Login                  |
| View Workouts       | Workouts Collection         |
| View Workout Details| Workout Item                |
| Create Workout Plan | Workout Plan Creator        |
| View Workout Plan   | Workout Plan Resource       |
| Create Playlist     | Playlist Creation           |
| View Playlist       | Playlist Resource           |
| Add Song            | Songs Collection            |
| Modify Song         | Song Item                   |
| Remove Song         | Song Item                   |
| Create Workout      | Workouts Collection         |
| Edit Workout        | Workout Item                |
| Delete Workout      | Workout Item                |
| Modify Playlist     | Playlist Item               |
| Delete Playlist     | Playlist Item               |
| Modify Workout Plan | Workout Plan Item           |
| Delete Workout Plan | Workout Plan Item           |


---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://www.hostinger.com/tutorials/best-wireframing-tools">https://www.hostinger.com/tutorials/best-wireframing-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

![All wireframes](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/4665ca5e-1d60-4a85-9029-e2f23a8c9bf9)
<img width="576" alt="Mobile Admin Song View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/f085ca9e-b19e-4067-9419-c2fe9daa2c95">
<img width="576" alt="Mobile Admin Workout View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/cc897652-2721-4cc7-87a0-fffc8fc02bd2">
<img width="576" alt="Mobile Login View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/6ee14638-00ba-4596-af4a-154ca6959367">
<img width="576" alt="Mobile Regsiter View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/f6cd9744-e770-4975-8cb3-d6ba22d4e9c5">
<img width="576" alt="User All Workout Plans Mobile View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/66e365d3-1f49-465c-8113-a980458e838f">
<img width="1696" alt="User All Workout Plans Web View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/ca24b1f1-9f59-4399-b157-6029fd9c1b6c">
<img width="576" alt="User Workout Plan Mobile View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/5d02dbab-4d5b-4f60-b467-aa1e8e6ab6ac">
<img width="1696" alt="User Workout Plan Web View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/23b8f3c4-8dd6-42b7-8174-4628274e7488">
<img width="1696" alt="Web Admin Song View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/d10df611-a85a-458d-8ebe-8d8bd48f57ea">
<img width="1696" alt="Web Admin Workout View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/60c782d6-a89f-4e59-9c83-3d32c2368eb8">
<img width="1696" alt="Web Login View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/213a0af1-9856-415f-9bda-405f1872484e">
<img width="1696" alt="Web Register View" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/85445b2e-c6a8-42f8-bf5e-bd1c58a6488c">

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: 

<img width="1369" alt="Screenshot 2024-05-12 at 21 07 32" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/326b6114-2af2-4b86-a412-98f6a535c9c1">


## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: 

### Login UI ###

![Login-UI](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/d1c28628-0608-48c3-af0d-5e120fe9255f)

### Register UI ###
![Register-UI](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/bafac91a-db21-4122-895a-c49267162b0b)

### Create Workout Plan UI ###
![User-create-workout-plan-UI](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/16bf90b2-cf2f-4085-8698-e23e6aa69a34)

### Admin Workout Managment UI ###
![User-workout-management-UI](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/05a4eabc-1b62-478f-9275-1e64a4f145b2)

### Admin Song Managment UI ###
![Admin-song-management-UI](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/0233173c-29ca-4cfa-b71f-76ba68efaf83)

### Admin Song Managment Show Playlist UI ###
![Admin-song-management-show-playlists-UI](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/dbfa793c-d0c2-42e5-bd09-58ad2957b744)

### Admin View All Songs UI ###
![Admin-all-songs-UI](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/1488ef20-7b1b-4b46-a644-b3595b7bc541)
4f-9f03-4cb5-909c-bfaf21e33749)

### Admin View All Workouts UI ###
![Admin-all-workouts-UI](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/a0f0a8ed-8ff4-41db-9fb8-acf7aa16aecf)

### Admin View All Workouts With Plans UI ###
![Admin-workout-included-plans-UI](https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/c22cf89b-d3d6-4f7a-b4c7-008395915410)


---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

:pencil2: 
### Goals

The primary goal of the Auxiliary service is to provide users with access to songs which can be used for **meditation**. Users can filter songs based on their preferred genre to find the songs es that suit their requirements.

### API Interaction
The service interacts with the Custom Workout Playlist Genereator RESTful API to retrieve data about meditation songs. Auxiliary service utilizes the **MeditationResource** and **SongResource** endpoints to access song information.


### Functionality

- **Retrieve Meditation Songs :** Users can retrieve a list of available meditation songs.
- **Filter Songs by Genre:** Users can filter songs by specifying a genre, allowing them to find songs that match their preferences.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: 
<img width="1206" alt="Screenshot 2024-05-13 at 10 59 11" src="https://github.com/Death-RAW/Java-To-Javascript-Code-To-Code-Translator/assets/61182412/9fb522c6-e2e4-4c05-8ef2-7210b0486f21">


---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Client|Kavindu|10| 
|Aux service|Sonali|10| 
|Client|Nirasha|10| 
|Client and Documentation|Iresh|10| 
