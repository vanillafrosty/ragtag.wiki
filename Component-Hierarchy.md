# React Component Hierarchy with Wireframes

![profile_page](https://i.imgur.com/ZDF3YEn.png)
![picshow_container](https://i.imgur.com/y0zqAjV.png)
![picnew_container](https://i.imgur.com/X8uth6U.png)
![explore_page](https://i.imgur.com/pTcsF4x.png)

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
    * ImageContainer
        * ProfilePicContainer
        * PicContainer
        * CommentsContainer
* SidebarContainer
    * ProfilePicContainer

![feed_container](https://i.imgur.com/tcFhg5P.png)
