#PROJECT PROPOSAL




 
[FB PRJ1 PROP.docx](https://github.com/sampathkumar203/project-1-FB/files/8405361/FB.PRJ1.PROP.docx)

## INRODUCTION


In this project, we created an application called "URL Generator" that generates a similar URL for the given picture. This can be achieved by retrieving an image from the Facebook account of the user using the "GraphAPI Tool" and the selected picture will send to Google cloud vision API, Based on the object, facial expressions, and text detected in the image by API, it will generate labels. Using those labels this app provides similar images related to the labels.



Similar Image Generator:

##TABLE OF CONTENTS

1. Description
2. Demonstration of Application working
3. GAE issues and GAE Datastore
4. JAVA code Documentation
5. Code
6. Youtube
7. Analytics Report


## 1.DESCRIPTION

1.1.  Code repository

[GitHub Code Repository](https://github.com/sampathkumar203/project-1-FB)

1.2  GitHub Commit History

![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/Screen%20Shot%202022-05-02%20at%208.48.36%20PM.png)


1.3 JAVA CLASS:-

 1.3.1 CloudVision.Java - This class performs the following task: 
    1) Invokes Cloud vision API and fetches the labels for the images retrieved from Facebook.
    2) Store and retrieve image_ID, image_URL, and the labels to/from the Datastore.

1.3.2 getImages.Java - This servlet is used to create google images search link using the label:
    1) All the labels are retrieved first and then concatenated.
    2) Then google search link is created and shown as the final output.
  
1.4 JSP Files:-
   
   1.4.1 home.JSP
    1) Provides an interface to select images either from Facebook or upload from the local file system.
    2) If the user selects an image from Facebook, then pass the selected image will be sent to the 
    servlet for processing.                                                  
    3) Upload the file from the local file system to the blob store and invoke the "Upload" servlet 
    for processing. 



   1.4.2
   
   1.4.2 label.JSP - share an image to your Facebook account -
    
    1) Display the response from the servlet containing the image and the corresponding labels 
    from CloudVision.
    2) Using the label to get similar images.
     


## 2. Demonstration of Application working:

  2.1 Home Page Of The Application


![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/homepage.png)

  2.2 Choose an Image from Facebook

![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/Screen%20Shot%202022-05-02%20at%206.59.07%20PM.png)

2.2.6. the image will be sent to Google Cloud vision API to generate Labels along with scores. Whichever labels return a score of more than 75% will be sent to Google Datastore along with ImageID and ImageUrl.


![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/Screen%20Shot%202022-05-02%20at%2010.36.39%20PM.png)


![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/Screen%20Shot%202022-05-02%20at%2010.37.03%20PM.png)


3.Google App Engine

Dashboard:
![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/Screen%20Shot%202022-05-02%20at%2011.00.09%20PM.png)

Image


## 4.JAVA CODE DOCUMENTATION

Java Doc: Click Here

## 5. Youtube

Link

## Analytics Report








  








