# Accessing Images
Our application uses carrierwave for uploading images. You can upload as many images as you want, and they get added to the Item Model and can be accessed as an attribute. Since we have mutliple images per item, they are accessed as an array. Say you have an Item instance called `item`. You can access images as such:

    item.images[0].url
    item.images[0].current_path
    item.images[0].identifier

# Different Versions
When an image is uploaded a few different versions of it are created. At present, our application has 4 different image sizes available.
* thumb: 50x50
* small: 100x100
* medium: 200x200
* default: 400x400
They can be accessed with suffixes as such.

    item.images[i].thumb.url    #thumb
    item.images[i].small.url    #small
    item.images[i].medium.url   #medium
    item.images[i].url          #default

The 'default' size is what all images are resized to when they are uploaded, so it does not have a corresponding suffix. If necessary, more versions of the images can be added. in app/uploaders/avatar_uploader.rb

#Displaying Images
In a view, images can be displayed as such:
    = image_tag item.images[i].url
Of course the appropriate version suffix can be added if a different version is desired.

#Iterating Through Images
The images array in each individual item model responds to the `each` iterator. This allows you to write code like this to display all images that are attached to a particular item.
    - item.images.each do |image|
      = image_tag(image.small.url)