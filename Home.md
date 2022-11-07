Welcome to CW1 Assessment: Testing by Brunaldo Cimo 

## Song List App
This java application is designed to be as a beta emulator to apps such as Spotify , YouTube music etc , it covers all 4 criteria that are addressed on CW1 assignment brief " 1) Add a new song to the list of songs ,  2) Remove a song from the list of songs , 3) Print a list of all the songs stored , 4) Print a list of songs over a given number of plays " It has be made user friendly for the terminal user although it has no Graphical User Interface (GUI) .
  
## Main Features


The application has the following features:
1. Add a new song to the list of songs
2. Remove a new song from the list of songs
3. Print a list of all the songs stored
4. Print a list of songs over a given number of plays

###Constructor 
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/89d589d6dca70554ff97e28f424883a75b7d5114/images/constructor.png)

### Removal tool from Songs.java page
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/beeef1eb09bea958384e62497759b944844f0725/images/removal%20song%20tool%20javatab2.png)

### Get count code for filter function
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/cf924ceb1658ec85d7e0ce8b49ab372009477cc2/images/Get%20count%20tool%20for%20filter%20function%20on%20Song%20javatab%20page.png)

###Tunes main code 
-Questions if you would like to see the Song list and displays after yes as input answer by terminal-
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/c3872a0dc33a9e4566d9c146627a4563978ccc93/images/TunesMain%20page%201.png)

![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/5cc7622b7caec92a4557ed47a62bec6164152b2e/images/print%20songs%20tunes%20main%20code.png)

Adding song to list function
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/2df7a1fd7062eb31dc2bd56007d835c77d98a87b/images/adding%20song%20code%203.png)

removing song from list function
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/2df7a1fd7062eb31dc2bd56007d835c77d98a87b/images/removing%20song%20code%204.png)

Filter Song list based on minimum by user terminal input Number for view count function
![image](https://user-images.githubusercontent.com/76502749/200206010-ec387ace-f6f9-4d8c-b432-63ff5d0dffdf.png)



### Testing
Insert sufficient screen shots to illustrate that all the features work.


### Starting section ( before printing songs option - (1) )
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/754078649a9823ce0d759840e4353033991e31e4/images/1.png)

### User insert Yes / Print a list of all the songs stored - (2)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/a06ab272ddf12d61c6ba8e36e3a3adda84f7576a/images/2.png)

### User inputs "Yes" / adding a song to the list - (3)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/a51e7162311925ea940dabb1a77781b1ffd92a68/images/3.png)

### Program requests song name / adding a song to the list - (4)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/0ff1d9b6959814b042cd765ceed6ced6aca94a20/images/4.png)

### User adds the artist-singer to terminal / adding song to the list - (5)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/46cfe58ee674ab1af9462423451608fe074f1551/images/5.png)

### Program requests play count / user inputs number / adding song to the list - (6)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/7b96367108997a4e9f246a3006f68b01dc9357ee/images/6.png)

### Song successfully listed as we can see on bottom / adding song to the list - (7)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/a67968ea1af2698cb1553fa543eb7b603b2c8aba/images/7.png)

### Remove song from list function ( user inserts "yes" to initiate ) /  Remove a song from the list of songs - (8)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/b328da8070d45ded92dc15bc21f88a75b8a2f945/images/8.png)

### User inputs the song he wants to be deleted from the list /  Remove a song from the list of songs - (9)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/cb13b4e1ec75ac38686a92a6163cb7fff87e1905/images/9.png)

### Song Successfully deleted from the list as we can see on bottom /  Remove a song from the list of songs - (10)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/6c2a8daafa35fe4463c46d354056b02430ee2c8c/images/10.png)

### Print a list of songs over a given number of plays ( for if user wants to filter songs based on a minimum of his choice amount of views ) if he inserts "yes" as an input answer process will commence (11)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/f499cbc4dfc5cec8dc28fce2ee4b72a104fa6477/images/11.png)

### User inserts desired minimum play count number /  Print a list of songs over a given number of plays (12)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/6686a28e447a192a0c876974be2418cbf1db8697/images/12.png)

### Song list filtered based on user input of minimum play count / views successfully! /  Print a list of songs over a given number of plays (13)
![Print All Songs Screenshot](https://github.com/cimem37/BNU_JAVA_CO452/blob/bd33464ecede943fbc8c6443636444b0083a1df8/images/13.png)


### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title="Dragostea Din Tei"<br/>artist="O-Zone"<br/>play count=156000000 | Song added | Song was instantly added | The program's function is designed for such task |

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | Song name = The Final Countdown | song removed | The song was succesfully removed instantly  | The code functions so it can delete songs based on their name given|
| Remove Song | Song name = My mother told me | Error Message / no deletion | This song was not on list hence no removal |This song was never on the list its logical that the system can not delete something thats not inside it's list  |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print Top Songs | plays = 1,000,000 | 11 Songs Printed | 11 total songs were printed  |   |
| Print Top Songs | playcount = 1000000000 | 1 Songs Printed | 1 total song was print  |   |
| Print Top Songs | play count = 30,000,000,000 | 9 Songs Printed |9 total songs were printed   |   |

## Evaluation

1. It would be an improvement to add an GUI ( Graphical User Interface ) ( useful extensions )
2. By design the application needs to have all songs inputted manually on the code / there is no option of many users adding multiple songs nor the space required for this idea. ( limitation )
3. I could manage to create a better program ( limitation )
4. It would be an improvement if the system could actually play the songs . ( useful extensions / limitation )
5. It would be an improvement to be able to have an online list of the top most listened songs of the users of the application .  ( useful extensions )