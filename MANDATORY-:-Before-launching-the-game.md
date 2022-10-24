# Before launching the game you need to do something.
If you are not a DocTeam developer, you need to do this!
When launching the game in a dev environement, without making the thing down here, you will get a screen that says everytime "DocTeam Login, please login etc..."
It's look like this : 
![image](https://user-images.githubusercontent.com/74488745/197502796-a9285661-bf0d-4ae1-8162-53ee192a5843.png)

## How to avoid this screen to pop up everytime ?
A simple function allow you to disable the screen to pop-up every time.
This function must be placed in Client Event/Client Proxy.
```java
DocTeamAPI.disableDevLogin();
```