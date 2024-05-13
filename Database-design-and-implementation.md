# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

**Table : User**

Represents a user in the system with attributes such as email, password, height, weight, user type, user token, and token expiration. This model will be used for authentication and storing basic user information.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|0-2147483647|stores user id|not null|primary key| 
|email|String|text with @ sign|email|not null|-| 
|password|String|encriptedtext|password|not null|-|
|height|float|0 -300|user height|0|-| 
|weight|float|0 -300|user weight|0|-| 
|user_type|String|Standard or Admin|User priviledge level|-|-| 
|user_token|String|#token|For authentication|-|-| 
|token_expiration|DateTime|#time|For sesson managment|-|-|
|workout_plan|Integer|0-2147483647|workout plan id|Ref|FK on workout_plan| 

**Table : Workout**

Represents a workout entity with attributes such as workout_name (name of the workout), duration (duration of the workout in seconds), workout_intensity (intensity level), equipment (required equipment), and workout_type (type of workout). 
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|workout_id|integer|0-2147483647|stores workout id|not null|primary key| 
|workout_name|String|text|name of the workout|not null|-| 
|duration|float|0 -300|time duration of workout|not null|-|
|workout_intensity|String|slow, mild, intermediate, fast, extreme|intensity of the workout|not null|-| 
|equipment|String|text|equipment used with workout|null|-| 
|workout_type|String|text|type of the workout|not null|-| 
|workout_plan_item|Integer|0-2147483647|workout plan item id|Ref|FK on workout_plan_item| 

**Table : WorkoutPlanItem**

Represents a workout within a workout plan, containing information such as a unique item ID, the associated workout plan's ID, and the linked workout's ID. Workout plan can have multiple workouts.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|item_id|integer|0-2147483647|stores workout plan item id|not null|primary key| 
|workout_plan_id|Integer|0-2147483647|workout plan id|Ref|FK on workout_plan| 
|workout_id|Integer|0-2147483647|workout id|Ref|FK on workout| 

**Table : WorkoutPlan**

Represents a workout plan entity with a unique identifier (workout_plan_id), a name (plan_name), a duration in seconds (duration), and associations with a user (user_id) and a playlist (playlist_id). It has a one-to-many relationship with WorkoutPlanItem, and it establishes bidirectional relationships with User and Playlist.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|workout_plan_id|integer|0-2147483647|stores workout plan item id|not null|primary key|
|plan_name|String|text|name of the workout plan|not null|-|  
|duration|float|0 -300|total duration of workout plan|not null|-|
|user_id|Integer|0-2147483647|user id|Ref|FK on user| 
|playlist_id|Integer|0-2147483647|playlist id|Ref|FK on playlist| 

**Table : Playlist**

The Playlist model represents a playlist which can play during workout, with attributes including a unique identifier (playlist_id) as the primary key and a duration (playlist_duration). One playlist can have mutiple songs. 
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|playlist_id|integer|0-2147483647|stores playlist id|not null|primary key|
|playlist_duration|float|0-300|time duration of playlist|not null|-|  

**Table : PlaylistItem**

Represents a song within a playlist, with a unique item_id as the primary key. It establishes foreign key relationships with both the Song and Playlist models through song_id and playlist_id, respectively. 
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|item_id|integer|0-2147483647|stores playlist item id|not null|primary key|
|song_id|Integer|0-2147483647|song id|Ref|FK on song| 
|playlist_id|Integer|0-2147483647|playlist id|Ref|FK on playlist| 

**Table : Song**

The Song model represents a musical track in a database, with attributes including a unique identifier (song_id), the name of the song (song_name), the artist or performer of the song (song_artist), the genre to which the song belongs (song_genre), and the duration of the song in minutes (song_duration). Additionally, it has a one-to-many relationship with the PlaylistItem model through the playlist_item attribute, indicating that a song can be associated with multiple playlist items
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|song_id|integer|0-2147483647|stores song id|not null|primary key|
|song_name|String|text|name of the song|not null|-| 
|song_artist|String|text|name of the artist|not null|-| 
|song_genre|String|text|genre of the song|not null|-| 
|song_duration|float|0-300|time duraion of song|not null|-|

:pencil2: *Do not forget to include a diagram presenting the relations*

---
![alt text](https://github.com/Death-RAW/ML_Archi_Diagram_Creator/assets/61182412/e0ac27f0-15db-4c61-97cc-74a66276592d)


## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Research & Implementation|Iresh|15| 
|Research & Implementation|Kavindu|15| 
|Research & Implementation|Sonali|15| 
|Research & Implementation|Nirasha|15| 
