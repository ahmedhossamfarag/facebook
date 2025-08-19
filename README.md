# Mini-Facebook

Mini-Facebook is a small social media platform built using Angular. Its a simple platform that allows users to create an account, login, and view published posts, view their friends, requests, suggestions, watch page, and marketplace page.

## Routes

- `/` - Home page
- `/friends` - Friend list
- `/friends/requests` - Friend requests
- `/friends/suggestions` - Friend suggestions
- `/watch` - Watch page
- `/marketplace` - Marketplace page

## Models

- `User` - User model(username, password)
- `UserData` - User data model(name, profile image)
- `UserRelation` - Relation model - used for friends and requests
- `UserPublished` - Published post model(date, content)
- `Product` - Product model(image, price, details, place)