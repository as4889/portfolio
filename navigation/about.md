---
layout: post
title: About
permalink: /about/
comments: true
gallery_images:
  - IMG_4198
---

<!-- markdownlint-disable MD033 -->

## Some stuff about me:

Here are some places I have lived.

<comment>
Flags are made using Wikipedia images
</comment>

<!-- The OCS grid grammar styles the container; JavaScript uses its id to add locations. -->
<div class="ocs__grid ocs__grid--card" id="grid_container">
    <!-- content will be added here by JavaScript -->
</div>

<script>
    // 1. Make a connection to the HTML container defined in the HTML div
    var container = document.getElementById("grid_container"); // This container connects to the HTML div

    // 2. Define a JavaScript object for our http source and our data rows for the Living in the World grid
    var http_source = "https://upload.wikimedia.org/wikipedia/commons/";
    var living_in_the_world = [
        {"flag": "0/01/Flag_of_California.svg", "greeting": "I have never lived in any other place besides California.", "description": "California - forever :)"},
        {"flag": "0/02/Flag_of_the_United_Kingdom.svg", "greeting": "I went to Europe a few years ago and was .", "description": "California - forever :)"},
    ];

    // 3a. The OCS card grid adjusts its columns to the available space.

    // 3b. Build grid items inside of our container for each row of data
    for (const location of living_in_the_world) {
        // Create a grid cell for each location
        var gridItem = document.createElement("div");
        gridItem.className = "ocs__grid-cell";
        // Add "img" HTML tag for the flag
        var img = document.createElement("img");
        img.className = "ocs__image-frame ocs__image-frame--thumbnail";
        img.src = http_source + location.flag; // concatenate the source and flag
        img.alt = location.flag + " Flag"; // add alt text for accessibility

        // Add "p" HTML tag for the description
        var description = document.createElement("p");
        description.textContent = location.description; // extract the description

        // Add "p" HTML tag for the greeting
        var greeting = document.createElement("p");
        greeting.textContent = location.greeting;  // extract the greeting

        // Append img and p HTML tags to the grid item DIV
        gridItem.appendChild(img);
        gridItem.appendChild(description);
        gridItem.appendChild(greeting);

        // Append the grid item DIV to the container DIV
        container.appendChild(gridItem);
    }
</script>

### Journey through Life

Here is what I did in California:

- 🏫 I went to the Elementary School Stone Ranch
- 🏫 Went to Oak Valley for middle school, took 2 years of GTT as my elective.
- 🏫 Now in Del norte, 9th grade freshman, taking Computer Animaton and CS.

### Culture, Family, and Fun

My hobbies are reading, drawing, and playing video games with my brother. I have been to London, Paris, Hawaii, and soon Japan for our 2026 Christmas trip.

- I grew up with being vegetarian as family traditon, not for religon.
- My family is bigger on my mother's side, and I grew up with some cousins, which we go on family trips with sometimes. I have a younger brother, two cats and two dogs, all girl pets. 
- I have done some CS before, but not much. My Dad works in that profession, and my mother used to be a teacher, now substitute after having me and my brother.
- I like reading manga and watching anime like Jjk, Bungo stray dogs, and so on. 
- I have been watching marvel ever since I was young, and am excited for Doomsday.

## Traveling

My family travels occasionally, mostly out of country, and it is always fun to take pictures there.

- I have been to Hawaii's islands, Moai and Kauai, and thats why my cats are named hawaii and kauai. Last time we were at Moai, my parents let me take one of my friends, and it was one of the best trips I've ever had
- I have been on two alaska cruises, one when I was little, and one that was a few years ago. We got to see the glaciers and unfortunatly how much smaller they were.
- I went to Europe two years ago, visting Paris, and we went up the effeil tower. We also vistited multiple museums and monuments.


<comment>
Gallery of Pics
</comment>
{% comment %}
Assign the one-per-line front matter list for the gallery iteration.
{% endcomment %}
{% assign gallery_images = page.gallery_images %}
<div class="ocs__grid ocs__grid--gallery">
  {% comment %}
  Render one OCS thumbnail for each filename in the list.{% endcomment %}
  {% for image in gallery_images %}
  <div class="ocs__grid-cell">
    <div class="ocs__image-frame ocs__image-frame--cover ocs__image-frame--thumbnail">
      <img src="{{site.baseurl}}/images/about/{{image}}" alt="Image {{forloop.index}}">
    </div>
  </div>
  {% endfor %}
</div>
<!-- Section 3: Image Galley is made using Style and HTML and GitHub /images -->


<style>
    .image-gallery {
        display: flex;
        flex-wrap: nowrap;
        overflow-x: auto;
        gap: 10px;
        }


    .image-gallery img {
        max-height: 150px;
        object-fit: cover;
        border-radius: 5px;
    }
</style>


<!-- This grid_container class is used by CSS styling and the id is used by JavaScript connection -->
<div class="grid-container" id="grid_container">
    <!-- content will be added here by JavaScript -->
</div> 
<img src="{{site.baseurl}}/images/about/IMG_4600" alt="First image">
<img src="{{site.baseurl}}/images/about/IMG_4198.jpg" alt="Second image">
<img src="{{site.baseurl}}/images/about/MY BROTHER.jpg" alt="Second image">