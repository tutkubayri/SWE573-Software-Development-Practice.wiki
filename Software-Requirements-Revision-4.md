**Functional Requirements**

* **Register - Login**
    * 1.1 User shall be able to register with name, username, email and password.
    * 1.2 User shall be able to login with username and password.
    * 1.3 Logged in user shall be able to logout.
    * 1.4 All registered users shall be able to join a community.

* **Communities**
    * 2.1 User shall be able to create a community by determining unique community name, community description and semantic tags.
    * 2.2 A community shall have a default post type which is consisting of name, description and semantic tag areas.

* **Community Specific Post Types**
    * 3.1 User shall be able to create a community specific post type for community by determining unique name, usage and whatever feature she/he wants by adding form areas.
    * 3.2 User who is creating a community specific post type shall be able to add form areas for the post type.
    * 3.3 User who is creating a community specific post type shall be able to decide whether a form area is required or not.
    * 3.4 Post that is created from community specific post type shall be able to store tex, number, date and enumaration.
 
* **Posts and Form Areas**
    * 4.1 Community member shall be able to create a post based on a community specific post type.
    * 4.2 Community specific post types shall be able to have areas for texts, numbers, dates and enumarations.
    * 4.3 Form areas which are URL of an image and URL of a video shall be able to be stored as text.
    * 4.4 User shall be able to search among post types by filling advanced search form of post type that she/he chooses.    
    * 4.5 User shall be able to give values for form areas that she/he chose as an enumaration.

* **WikiData**
    * 5.1 User shall be able to add semantic tag to community that she/he created.
    * 5.2 User shall be able to add semantic tag to community specific post type that she/he created.
    * 5.3 User shall be able to add semantic tag to post that she/he created.
    * 5.4 Q codes and labels of semantic tag fields of communities, community specific post types and posts shall be able to come from WikiData.

**Non-Functional Requirements**

    * 1.1 System shall be able to take semantic tags that come from WikiData with elimination of tags that have the same label.
    * 1.2 System shall be able to show semantic tag recommandation from WikiData for not only one word but also how many word that user enters.


* 1.1 User shall be able to browse the site without being registered.
* 1.2 User shall be able to  create a community after being registered.
* 1.3 User shall be able to create a data type after being registered.
* 1.4 User shall be able to join a community after being registered.
* 1.5 User shall be able to create a community in one step.
