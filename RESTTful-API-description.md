# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The Custom Workout Playlist Generator API revolutionizes the creation of personalized workout playlists, focusing on users, workouts, music tracks, and genres. Users manage profiles with personal details and workout activities, forming a nexus with workout creation. A diverse catalog of music playlists enriches user choices, while workouts act as the foundation, defining exercise sessions and influencing playlist content. Genres offer a layer of personalization, guiding users to tracks aligning with preferences and fitness goals. Notably, our API draws inspiration from the Spotify API, aligning with its CRUD REST functionality. The Spotify API, exemplified by applications like Runkeeper, influences our design choices. However, our distinctiveness lies in prioritizing personalized workout experiences, integrating specific workout patterns into playlist curation. This GitHub Wiki overview provides insights into our API's unique features, industry alignment, and its differentiating factors compared to existing solutions like Spotify.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---
![Architecture Diagram](https://github-production-user-asset-6210df.s3.amazonaws.com/24974862/302202474-603728b8-6ec4-4d0c-9302-a17d29857f2d.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240205%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240205T070702Z&X-Amz-Expires=300&X-Amz-Signature=02f78a3102fac7499c952d86b91a3680358ede6ba20739eb21de434eeaed567f&X-Amz-SignedHeaders=host&actor_id=24974862&key_id=0&repo_id=698860514)

The Custom Workout Playlist Generator API is designed to facilitate the creation and management of personalized workout playlists for users. In this context, the main concepts revolve around users, workouts, music tracks, and genres.

Users: The API allows users to manage their profiles, encompassing basic information and activity details. A user profile contains information such as the user's personal details and their workout activity. 

Music Playlists: The API maintains a catalog of available music playlists, serving as a resource for users to choose from when creating their workout playlists. Music tracks represent individual songs that users can incorporate into their workouts, enhancing the overall exercise experience.

Workouts: Workouts are a central concept, allowing users to create, read, update, and delete workout information. Users can retrieve details about existing workouts, modify workout details, and even create new workouts. Workouts play a pivotal role in the customization of playlists, as they define the structure and content of each exercise session.

Genres: Genres are another key concept in the API, providing a list of music genres suitable for workouts. Users can explore these genres to find tracks that align with their preferences and fitness goals. The inclusion of genres adds an extra layer of personalization to the workout playlist creation process.

Relations Among Concepts:
Users can create and manage workouts, forming an association between the user profile and workout concepts. Workouts are linked to music tracks, as users select specific tracks to include in their workout routines. Genres influence the selection of music tracks, creating a relationship between the genres and music tracks concepts. Users can modify their profiles, affecting their overall engagement with the API and potentially influencing the workout creation process.


---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

Example Client : Fitness Tracker App

The fitness tracker app aims to provide a comprehensive fitness tracking and workout planning experience for its users. Users can track their exercise routines, set fitness goals, and receive personalized workout recommendations based on their preferences and fitness levels.

User Profile Management : The fitness app uses the API to allow users to manage their profiles. This includes updating personal details, viewing workout activity, and accessing a snapshot of recent engagement.

Workout Creation and Modification : Users can create new workouts, modify existing ones, and retrieve details about their routines through the API. The app seamlessly integrates the workout creation process, empowering users to customize their exercise sessions.

Playlist Generation :The fitness app dynamically generates workout playlists based on user-defined preferences, selected music tracks, and workout structures. It integrates the Music Tracks and Genres concepts to offer a personalized and motivating exercise soundtrack.

Example Service : Meditation and Relaxation App Backend

A backend service of a meditation and relaxation app focuses on delivering a calming and stress-relieving experience for users. It provides guided meditation sessions, ambient sounds, and relaxation exercises to promote mental well-being.

Adaptive Relaxation Playlists: Leveraging the Music Tracks and Genres concepts, the meditation app's backend service creates adaptive relaxation playlists. It uses the API to fetch calming music tracks, aligning with the user's selected genres and creating a calming atmosphere for meditation sessions.

Workout Modification for Relaxation Sessions: While traditionally associated with fitness, the API's flexible design allows the meditation app to repurpose the concept of workouts for relaxation sessions. Users can modify their relaxation routines, influencing the selection of ambient sounds, meditation guides, and the overall meditation environment.

By catering to a client and service like fitness tracker app and the relaxation app backend service, the Custom Workout Playlist Generator API demonstrates its versatility in supporting diverse functionalities across different ends.


---




## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



To gain a deeper understanding of existing solutions in the domain of workout playlist generation, we explored various APIs. One notable API that shares similarities with our Custom Workout Playlist Generator API is the Spotify API. The Spotify API is a comprehensive platform that provides functionality for creating, managing, and personalizing playlists, aligning with the core features of our API.

Functionality of the Spotify API:

The Spotify API offers a range of functionalities that resonate with our Custom Workout Playlist Generator API. It allows users to manage their profiles, create, read, update, and delete playlists, and access a vast catalog of music tracks. Users can explore different genres and select specific tracks to include in their playlists, enhancing the overall customization experience. The API also provides features for retrieving user activity, such as recently played tracks and user playlists.

Classification of the Spotify API:

The Spotify API falls under the category of CRUD REST (Create, Read, Update, Delete Representational State Transfer) as it allows users to perform basic operations on resources like playlists and tracks. It also incorporates elements of pure REST by adhering to RESTful principles, emphasizing stateless communication and resource-oriented design. 

Example Client Using the Spotify API:

A notable example of a client using the Spotify API is the application "Runkeeper." Runkeeper integrates with the Spotify API to enhance the workout experience for its users. The integration allows Runkeeper users to sync their Spotify playlists directly with the app, providing a seamless music experience during their workouts. This exemplifies how third-party applications can leverage the Spotify API to enhance their functionality.

Distinguishing our workout playlist API from Spotify

In contrast to Spotify's emphasis on user-generated playlists and general song recommendations, our Custom Workout Playlist Generator API aims to offer a highly personalized music experience. Our application considers not only playlists created by individuals but also integrates specific workout types and patterns into the playlist curation process. This distinction sets our API apart, as it goes beyond generic recommendations, providing a unique and tailored approach to enhance the workout journey for our users.


This exploration of the Spotify API serves as a valuable reference point for our Custom Workout Playlist Generator API, informing our design choices and offering insights into industry best practices.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Research|Iresh|10| 
|Documentation|Kavindu|10| 
|Research|Sonali|10| 
|Documentation|Nirasha|10| 

Detailed description of the work breakdown will be added in due time.