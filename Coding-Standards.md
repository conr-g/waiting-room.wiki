# Javascript

## React
### Naming Conventions

A Component (file)name should always be capitalized - MyComponent.js

Tests should be the componentname.test - MyComponent.test.js

### File Structure

One common way to structure projects is to use a **component-centric** file layout. I.e. locate CSS, JS, and tests together inside folders grouped by feature or route.

    common/
      Avatar.js
      Avatar.css
      APIUtils.js
      APIUtils.test.js
    feed/
      index.js
      Feed.js
      Feed.css
      FeedStory.js
      FeedStory.test.js
      FeedAPI.js
    profile/
      index.js
      Profile.js
      ProfileHeader.js
      ProfileHeader.css
      ProfileAPI.js

**Avoid too much nesting**

There are many pain points associated with deep directory nesting in JavaScript projects. It becomes harder to write relative imports between them, or to update those imports when the files are moved. Unless you have a very compelling reason to use a deep folder structure, consider limiting yourself to a maximum of three or four nested folders within a single project. Of course, this is only a recommendation, and it may not be relevant to your project.


# Java

Play Async? @conr-g

# MongoDB