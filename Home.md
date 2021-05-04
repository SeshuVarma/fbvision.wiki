Welcome to the Project1002 wiki!

## Introduction

In this project, we created an appication called **"Similar Image Generator"** that generates a similar image for the given picture. This can be achieved by either selecting the picture from a local machine or retrieve an image from the Facebook account of the user using "GraphAPI Tool" and the selected picture will send to Google cloud vision API, Based on the object, facial expressions, text detected in the image by API, it will generate labels. Using those labels this app provides similar images realted to the labels.

Similar Image Generator: [Application URL](https://alert-autumn-309403.df.r.appspot.com/)

## Table of contents

[1. Description](http://csweb01.csueastbay.edu/~mj1710/doc/Upload.htm)
2. Demonstration of Application working
3. GAE issues and GAE Datastore
4. JAVA code Documentation
5. Code
6. Youtube
7. Analytics Report

## **1. Description:**

### 1.1 Code repository

[Github Code Repository:](https://github.com/Kavithad04/Project1002)

### 1.2 Project Proposal

[Project Proposal](https://github.com/prcsueb/Project1/wiki/MockUp-UI)

### 1.3 GitHub Commit History

<img width="822" alt="Image (93)" src="https://github.com/SeshuVarma/fbvision/blob/main/Screenshots/1.jpeg">

<img width="863" alt="Image (94)" src="https://github.com/SeshuVarma/fbvision/blob/main/Screenshots/2.jpeg">

### 1.4 Java Class:-

    1.4.1 CloudVision.Java - This class performs the following task: 
        1) Invokes Cloud vision API and fetch the labels for the images retrieved from Facebook.
        2) Store and retrieve image_ID, image_URL, and the labels to/from the Datastore.

    1.4.2 Upload.Java - This class performs the following task:
        1) Invokes Cloud vision API and fetch the labels for the images uploaded to blobstore from Desktop.
        2) Store and retrieve image_ID, image_URL, and the labels to/from the Datastore.

### 1.5 JSP Files:-

    1.5.1 Home.JSP -
        1) Provides an interface to select images either from Facebook or upload from the local file system.
        2) If the user selects an image from Facebook, then pass the selected image will be sent to the 
        servlet for processing.                                                  
        3) Upload the file from the local file system to the blobstore and invoke the "Upload" servlet 
        for processing. 

    1.5.2 Labels.JSP - share an image to Facebook account -
        1) Display the response from the servlet containing the image and the corresponding labels 
        from CloudVision.
        2) Using the label get the similar images.

## **2. Demonstration of Application working:**

### 2.1 Home Page of the Application

<img width="763" alt="Image (70)" src="https://github.com/SeshuVarma/fbvision/blob/main/Screenshots/3.png">

### 2.2 Choose an Image from Facebook

    2.2.1 Click on "Choose from Facebook" and then the user can log in to their Facebook account

<img width="800" alt="Image - 2020-12-03T002448 983" src="https://github.com/SeshuVarma/fbvision/blob/main/Screenshots/4.jpeg">

    2.2.2 After log in to Facebook, User can see their name "Continue as 'Your Username'" 

<img width="800" alt="Image - 2020-12-03T002518 488" src="https://github.com/SeshuVarma/fbvision/blob/main/Screenshots/5.jpeg">

    2.2.3 Click on the "Continue as 'Your Username'" button, it will redirect to the next page. In that page, 
    user can see all the images what they are having in their account. Also, the user can choose an image to 
    generate hashtags by clicking on the image. Also, the user currently has 3 images, another image can be added 
    to the user's timeline. The same will be displayed on the "Hashtag generator" Application when I click 
    "countinue as 'user name'"

<img width="800" alt="https://github.com/SeshuVarma/fbvision/blob/main/Screenshots/6.jpeg">

<img width="800" alt="Image - 2020-12-03T011017 140" src="https://github.com/SeshuVarma/fbvision/blob/main/Screenshots/7.jpeg">

    2.2.4 Newly added photo is showing on the Application

<img width="800" alt="Image - 2020-12-03T011021 363" src="https://github.com/SeshuVarma/fbvision/blob/main/Screenshots/8.jpeg">

    2.2.5 User can select any photo for processing the labels 

<img width="800" alt="Image - 2020-12-03T003520 141" src="https://github.com/SeshuVarma/fbvision/blob/main/Screenshots/9.jpeg">

    2.2.6 After choosing the image when the user clicks the "Generate" button, the image will be sent to 
    Google Cloud vision API to generate Labels along with scores. Whichever labels return a score of more than 
    75% will be sent to Google Datastore along with ImageID and ImageUrl.

<img width="800" alt="Image - 2020-12-03T004246 700" src="https://github.com/SeshuVarma/fbvision/blob/main/Screenshots/10.jpeg">



## **3. GAE issues and GAE Datastore:**

In this project, we did not face any issue with the Google App Engine and Google Datastore but we faced an issue on the below scenarios 

### 3.1 Issues faced in this project:

    3.1.1 Cannot share multiple hashtags on Facebook along with an image because of a new policy by Facebook, If the 
    user wants an image to include a hashtag, then the user has to type by themselves.

    3.1.2 Instagram - In the Project proposal it has been mentioned that we also share an image with hashtags 
    on Instagram too but Instagram APIs are available only for Business accounts not for  Personal Facebook 
    profiles. 

### 3.2 Google DataStore:

    3.2.1 **Storing the Data:** In this Application, we store image_ID, image_URL, and resulting labels which 
    has a score above 75% to the Entity "User_images" in the datastore 
 
    3.2.2 Retrieving the Data: To retrieve the stored data, we run a query that pulls the specific row from 
    the "User_images" whose image_ID equals the one provided in the query and sends the response back 
    to the browser.

**And the Query we used is**   

`Query q = new Query("User_Images.")`
          `.setFilter(new Query.FilterPredicate("image_id", Query.FilterOperator.EQUAL, imageId));`

### 3.3 Datastore Dashboard:

We have created three Entity just for our verification and the one we used for our project is "User_Images"

    3.3.1 "User_Images" Entity

![User Images](https://github.com/SeshuVarma/fbvision/blob/main/Docs/User_Images.PNG)

### 3.4 Entity and the properties

![Entity and the properties](https://github.com/SeshuVarma/fbvision/blob/main/Docs/Entities%20and%20properties.PNG)

### 3.3 Google App Engine:

**Dashboard:** 

![Google App Engine](https://github.com/SeshuVarma/fbvision/blob/main/Docs/GAE_AppEngine.PNG)

## **4. JAVA code Documentation:**

Java Doc: [Click here ](http://csweb01.csueastbay.edu/~mj1710/doc/Upload.html)

## **5. Code:**

[Github Code repository path:](https://github.com/Kavithad04/Project1002)

[Images sent to Google Cloud Vision API](https://github.com/Kavithad04/Project1002/issues/7)

## **6. Youtube:**
[Youtube demonstration](https://www.youtube.com/watch?v=czw6c6dd068)

## 7. Analytics Report
[Report](https://drive.google.com/file/d/1oIfFwprbGrSYXfWt4-Zns51xgfNxg-fE/view?usp=sharing)
