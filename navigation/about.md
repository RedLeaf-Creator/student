---
layout: post
title: About
permalink: /about/
comments: true
---

## As a conversation Starter

Here are some places I have lived.

<!-- Flags are made using Wikipedia images -->

<style>
    /* Style looks pretty compact, 
       - grid-container and grid-item are referenced the code 
    */
    .grid-container {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); /* Dynamic columns */
        gap: 10px;
    }
    .grid-item {
        text-align: center;
    }
    .grid-item img {
        width: 100%;
        height: 100px; /* Fixed height for uniformity */
        object-fit: contain; /* Ensure the image fits within the fixed height */
    }
    .grid-item p {
        margin: 5px 0; /* Add some margin for spacing */
    }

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

<script>
    // 1. Make a connection to the HTML container defined in the HTML div
    var container = document.getElementById("grid_container"); // This container connects to the HTML div

    // 2. Define a JavaScript object for our http source and our data rows for the Living in the World grid
    var living_in_the_world = [
        {"flag": "https://en.wikipedia.org/wiki/Flag_of_California#/media/File:Flag_of_California.svg", "greeting": "Hello", "description": "California - 17 years"},
    ];

    // 3a. Consider how to update style count for size of container
    // The grid-template-columns has been defined as dynamic with auto-fill and minmax

    // 3b. Build grid items inside of our container for each row of data
    for (const location of living_in_the_world) {
        // Create a "div" with "class grid-item" for each row
        var gridItem = document.createElement("div");
        gridItem.className = "grid-item";  // This class name connects the gridItem to the CSS style elements
        // Add "img" HTML tag for the flag
        var img = document.createElement("img");
        img.src = location.flag; // concatenate the source and flag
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

Here is what I did at those places

- 🏫 Preschool/Elementary School in Turtleback and Chaparral Elementary School (CA)
- 🏫 Middle and High School in Oak valley, Del Norte (CA), Gratitude in 2026

### Culture, Family, and Fun

Everything for me is when I'm around my family.

- My mother told me that my family is from Spanish, France, Germany, Middle Eastern, English and Irish.
- My family is pretty big (MY mother/Gerty, father/Louis, sister/Stephy, my boyfriend/Louie and my dog/Gabe)
- The gallery of pics has some of my family, fun, culture and faith memories.

<!-- Gallery of Pics, scroll to the right for more ... -->
<div class="image-gallery">
  <a href="https://en.wikipedia.org/wiki/File:2ChocolateChipCookies.jpg" target="_blank">My favorite dessert: Cookies</a>
  <a href="https://en.wikipedia.org/wiki/File:(Pasta)_by_David_Adam_Kess_(pic.2).jpg" target="_blank">My favorite food: Pasta</a>
  <a href="https://en.wikipedia.org/wiki/File:A_Series_of_Unfortunate_Events_Logo.jpg" target="_blank">My favorite show: A Series Of Unfortunate Events</a>
  <a href="https://upload.wikimedia.org/wikipedia/commons/5/55/Justin_Bieber_in_Rosemont%2C_Illinois_%282015%29_%28cropped%29.jpg" target="_blank">My favorite song: Baby by Justin Bieber (image)</a>
  <a href="https://en.wikipedia.org/wiki/File:Art-portrait-collage_2.jpg" target="_blank">My favorite subject: Art</a>
  <img src="{{site.baseurl}}/images/about/missionary.jpg" alt="Image 1">

</div>