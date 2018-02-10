Some things that users want are not covered by the default theme options, but that doesn’t mean they’re impossible!  

![Advanced Options >](https://user-images.githubusercontent.com/28949509/33772582-022b20ce-dc2d-11e7-8c40-30b6d150db01.png)  
![Add Custom CSS](https://user-images.githubusercontent.com/28949509/33772630-3b2e9554-dc2d-11e7-91a0-b3154f63073f.png)

***

You can use any combination of these as long as you put each one on a new line. Also, if any of them conflict, the last one in the list will be the dominant one.

##### Remove post permalinks
```css
.permalink {
    display: none;
}
.reblog-icon {
    margin-left: -3px;
}
```

##### Remove reblog button on certain posts
Example given removes reblogs on posts tagged "dont reblog".
To use a different tag, simply replace that part of this code with your own tag, with underscores replacing spaces or other non-text characters.
```css
.post.dont_reblog .reblog_button {
    display: none !important;
}
```

##### Make all the navigation links lowercase
```css
nav a {
    text-transform: lowercase;
}
```

##### Make all the navigation links uppercase
```css
nav a {
    text-transform: uppercase;
}
```

##### Underline links in posts
```css
article p a, article ul a {
    text-decoration: underline;
}
```

##### Put a notice under your ask box
```css
#ask_form + footer .controls::before {
    content: "Your message here";
}
```

##### Label tags section on posts
```css
section.tags::before {
    content: "Tags:\2000";
}
```

##### Change/remove icon on tags
```css
a.tag::before {
    content: "🏷️ ";
}
```

##### Stop the sidebar scrolling with the page
```css
aside#sidebar {
    position: absolute;
}
```