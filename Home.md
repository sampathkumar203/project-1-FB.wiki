## 
## INTRODUCTION

In this project, We use Facebook developer space to create a web app that can be accessed using Google cloud.

After deploying Google App Engine Standard Java Project to google cloud, we will update our application access url in facebook developer space to grant public access.

Our GAE project accesses photos from Facebook profile, sends them to Google Cloud Vision API for processing.
Once the labels are generated, we use those labels to generate a URL and store them in Datastore.

Project URL:- https://facebookurl.ue.r.appspot.com/

##TABLE OF CONTENTS

1. Description.
2. Workflow
3. Facebook Developer Space
4. Google Cloud datastore
5. Application Demonstration
6. Youtube
7. Analytics Report


## 1.DESCRIPTION

1.1.  Code repository

[GitHub Code Repository](https://github.com/sampathkumar203/project-1-FB)

1.2  GitHub Commit History

![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/Screen%20Shot%202022-05-02%20at%208.48.36%20PM.png)


1.3 Important Files & Classes:-

1.3.1 CloudVision.Java - This Java class hits Cloud vision API to fetches the labels for the image that are retrieved from Facebook. Stores and retrieves image_ID, image_URL, and the labels to/from the Datastore.

1.3.2 getImages.Java - This servlet is used to create google images search link using the labels. All the labels are retrieved first and then concatenated. 
   
1.3.3 home.JSP - It provides an interface to select images either from Facebook or upload from the local file system. If choosing facebook as image source, it then prompts us to choose the image.

## 2. Workflow :
   
1. Access Facebook developer space and create an app.
2. Create a GAE project to deploy in google cloud.
3. Update website URLs in Facebook Developer space to get the access to facebook application.
4. Choose the image from the facebook
5. Cloud Vision API to process the Image and generates the labels.
6. Using the labels, generate the appriopriate image url and store it i datastore.


## 3. Faceboook Developer Space:

We need to create an app in facebook developer space and make the app deployment live to access it from GAE Deployment URL.
Once GAE project is deployed to Google Cloud, we have to update the url in Fb developer space.

![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/Screen%20Shot%202022-05-03%20at%2012.00.53%20AM.png)

## 4. Google Cloud Services. Google cloud storage & Datastore

We need to create a new bucket to upload and store the images in Google cloud storage.

![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/Screen%20Shot%202022-05-02%20at%2011.00.09%20PM.png)

![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/Screen%20Shot%202022-05-03%20at%2012.10.47%20AM.png)

![]( https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/image.png)


## 5. Application Demonstration : 

  5.1 Home Page Of The Application

![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/choose%20facebook.png)
  5.2 Choose an Image from Facebook

![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/facebook%20Images.png)

  5.3 Select Click Here option to select the Image
I
mage
  
  5.4 After Selecting the Image it will redirect to the next page 
Image

  5.5 Labels will be generated to the respected image with a button "Get Link"

![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/selected%20img.png)

  5.6 When we click "Get link" button it will redirects to the page with the reespected  generated link.
Image
  
  5.7 When we select the link it will take us to Respected Google page

![](https://github.com/sampathkumar203/project-1-FB/blob/main/IMAGES/op1.png)

## 6.Youtube Link:

Link:- https://youtu.be/8eC2_XJzUkk


## 7.Analytics Report:









  








