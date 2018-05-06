# React Component Hierarchy with Wireframes

# Navbar
* NavbarContainer
    * Logo and Title
    * UserSearchContainer (if logged in)
    * Log In / Sign Up (if logged out)
    * Explore, Notifications, Profile (if logged in)

![navbar_container](https://i.imgur.com/wRjuwQa.png)

# Log in / Sign up form
* NavbarContainer
* SessionPicContainer
* SessionFormContainer

![session_container](https://i.imgur.com/QpDH1Tb.png)

# User Search
* UserSearchContainer
    * UserSearchItem
        * ProfilePicContainer

![user_search](https://i.imgur.com/8TMzaBj.png)

# User Feed (home page)
* NavbarContainer
* FeedContainer
    * PostContainer
        * ProfilePicContainer
        * PicContainer
        * CommentsContainer
* SidebarContainer
    * ProfilePicContainer

![feed_container](https://i.imgur.com/0s6p59F.png)

# Explore Page
* NavbarContainer
* PostLiteContainer

![explore_page](https://i.imgur.com/S1pSy6w.png)

# User Profile 
* NavbarContainer
* ProfileInfoContainer
* PostLiteContainer

![profile_page](https://i.imgur.com/S5xh4Mt.png)


# New Post 
* PostFormContainer

![picnew_container](https://i.imgur.com/98ndky8.png)


# Individual Post
* PostShowContainer

![picshow_container](https://i.imgur.com/GdwWEFm.png)
