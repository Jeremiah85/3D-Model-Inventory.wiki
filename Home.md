1. [What Is 3D Model Inventory?](#what-is-3d-model-inventory)
2. [Why Was 3D Model Inventory Made?](#why-was-3d-model-inventory-made)
3. [What Does 3D Model Inventory Do?](#what-does-3d-model-inventory-do)
4. [What Comes Next?](#what-comes-next)

## What Is 3D Model Inventory?

3D Model Inventory is a simple Python 3 application with a SQLite database that lets you store information about each printable 3D model, Artist, and Model Source in your collection. Currently, it can display a table with your models, artists, or sources and allow you to search them. It also supports adding new models to the database. I consider this to be the base level of functionality and I intend to use it as a foundation to continue adding new features as I have the time.

## Why Was 3D Model Inventory Made?

I originally starting an inventory spreadsheet of the models that I acquired from various sources hoping that this would keep them organized enough that I could find the models I was looking for when I wanted to print them. This plan held up for the first few hundred but now that I have reached over 2,500 models adding new models was starting to be a chore. At the same time, I wanted to start teaching myself Python and decided to take this opportunity to do both. It is entirely possible that I have bit off more than I can chew but I am willing to keep at it. 

## What Does 3D Model Inventory Do?

This application keeps the following information:

### Model

* Model
    * The model's name.
* Set
    * What set/army/collection if any this model belongs to.
* Artist
    * The artist that created the model. This is entered using a dropdown that is populated from the artists table.
* Source
    * The source that the model comes from, e.g., Patreon or Kickstarter. This is entered using a dropdown that is populated from the sources table.
* Source Note
    * A note about the source. I use this to store the month and year I received a model from Patreon mainly.
* Supports
    * True/False. Whether or not the model has pre-supports.
* Format
    * What format the file is in, e.g., STL or LYS.
* Folder
    * What folder a model is stored on your hard drive. I organize my models my artist which is why this value is entered with the artist
* Printed
    * True/False. Whether or not I have printed the model.

### Artist

* Name
    * The artist's name.
* Website
    * The artist's website if any.
* Email
    * The artist's email address if any.
* Folder
    * The name of the folder on my hard drive associated with the artist.

### Source

* Name
    * The name of the source.
* Website
    * The Source's website

## What Comes Next?

The next major feature I plan on working on will be adding tags. I haven't figured out exactly how I want to integrate this into the GUI yet so that will require some planning. I would also like to add export to CSV and deleting objects from the tables.