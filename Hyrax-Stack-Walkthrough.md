This guide assumes you are staring with a template generated instance of Hyrax. 

## Goals:

* Understand the way an item in Hyrax
  * is displayed in the **User Interface**, 
  * is represented in the application **Code** 
  * is stored in **Fedora** Commons
  * is indexed in **Solr**

### Prerequisites 
* Install and configure Hyrax with at least one work type
* Set background jobs to run inline or start background workers
* Start Solr, Fedora, and Rails web server `HOST='0.0.0.0' rails hydra:server`

## Steps
1. Inspect an empty repository  
You rarely see this in the real world...
    * **User Interface:** go to [http://localhost:3000](http://localhost:3000), click on the search icon  
        *you should see a message like "No results found for your search"*  
    * **Code:** in a new window, `rails console`, then enter `Etd.count`, then `Collection.count`  
        *both should return 0*  
    * **Fedora:** go to [http://localhost:8984/rest/](http://localhost:8984/rest/)  
        *check the number of children*  
    * **Solr:** go to [http://localhost:8983/solr/#/hydra-development](http://localhost:8983/solr/#/hydra-development)  
        *note the document counts under "Statistics"*

1. Set up a user and create a work using the **User Interface**
    1. Go to go to [http://localhost:3000](http://localhost:3000), click on the
       [Login](http://localhost:3000/users/sign_in?locale=en) link in the upper right hand corner
    1. If you haven't created a user yet, click the [Sign up](http://localhost:3000/users/sign_up?locale=en) 
       link just below the login button
    1. Enter your chosen e-mail and password
    1. If you're not already there, click on the [Dashboard](http://localhost:3000/dashboard?locale=en)
       link to go to your user dashboard
    1. Click on the [Create Work](http://localhost:3000/concern/etds/new?locale=en) link
       to add a new item to the repository  
       *Notice the Requirements section in the* **SAVE WORK** *panel*
    1. Fill out the fields marked with blue `required` labels  
       *Notice the Requirements section in the* **SAVE WORK** *panel*
    1. Click on the [Files](http://localhost:3000/concern/etds/new?locale=en#files) tab
    1. Click on the **+ Add Files** button and select a file to upload  
       *NOTE: there are sample files to use in your `tutorial/samples` folder*  
       *Notice the Requirements section in the* **SAVE WORK** *panel*
    1. Click the checkbox for the deposit agreement and click the **SAVE** button
    1. Wait a second and take a look at your new ETD!

1. Now that you have something in your repository, let's take a look at it
    * **User Interface:** go to [http://localhost:3000](http://localhost:3000), click on the search icon  
        *you should see your new item listed in the results along with a facet list to the left*  
    * **Code:** check `Etd.count`, then `Collection.count` again  
        *you now have 1 Etd and no collections*  
    * **Fedora:** go to [http://localhost:8984/rest/](http://localhost:8984/rest/) and you'll see a new child container.  
        Click on the link to [http://localhost:8984/rest/dev](http://localhost:8984/rest/dev) and take a look  
        *note the number of children in this container*  
    * **Solr:** go to [http://localhost:8983/solr/#/hydra-development](http://localhost:8983/solr/#/hydra-development)  
        *check whether the document counts under "Statistics" has changed*

1. Find a work by it's ID
    * **User Interface:** go to http://localhost:3000/concerns/etds/**ID**
    * **Code:** `e = Etd.find(id)`  
    * **Fedora:** First find the work using the rails console, the get a link to it using `e.uri`
    * **Solr:** go to [http://localhost:8983/solr/#/hydra-development](http://localhost:8983/solr/#/hydra-development)  

## Exercises
1. Add an optional field using the **User Interface**
    * Verify the change in the **Code**.  *HINT* use the ID in the url and use it to find the item using the console.  
    You might need to use the `.reload` method to refresh attributes in memory.
    * Verify the change in **Fedora**.
    * Verify the change in **Solr**.

1. What other fields are available? Does what you see in the **User Interface** match the code at [hyrax/basic_metadata.rb](https://github.com/projecthydra-labs/hyrax/blob/master/app/models/concerns/hyrax/basic_metadata.rb)?  
Also see: [https://github.com/no-reply/sufia-profile/blob/master/profile.md](https://github.com/no-reply/sufia-profile/blob/master/profile.md)

1. What happens when you add multiple entries for a field?

1. What happens when you remove all the entries for a field?

1. Add a second description using the console. *HINT* you'll need to use the `.save` method to make changes in memory permanent in Solr and Fedora.
    * Verify the change in the **User Interface**.
    * Verify the change in **Fedora**.
    * Verify the change in **Solr**.

1. Find the access controls in **Fedora**
    * Change the access control using the **User Interface**
    * What changes in **Fedora**

1. Create an empty Collection using the **User Interface**
    * Verify that `Collection.count` has changed in the rails console
    * What does the collection look like in **Code**?
    * What does the collection look like in **Fedora**?
    * What does the collection look like in **Solr**?

1. Add an ETD to your collection using the **User Interface**
    * What does the etd look like in **CODE**
    * What does the collection look like now in **Code**?
    * What does the collection look like now in **Fedora**?
    * What does the collection look like now in **Solr**?
    * What does the etd look like in **Solr**?

1. Attach and image to an ETD using the UI.  Then look at FileSets (`#file_sets`) and Files (`#files`) in the rails console
    1. Find the original file_name
    1. Display the width, height, color_space, profile_name, size, mime_type, fits_version
    1. Inspect the content
    1. show predicate mappings inherited from Hydra::Works::Characterization::ImageSchema
    https://github.com/projecthydra/hydra-works/blob/master/lib/hydra/works/characterization/schema/image_schema.rb