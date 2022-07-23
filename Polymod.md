## Before reading
Kade Engine uses polymod features to install mods in Kade Engine but is very outdated.
<br> For now polymod just let you to install new Characters and Songs.

## Formatting
First we need to know how to build a mod in polymod format.

***

**We go to the mods folder of our Kade Engine and create a new folder for our modpack.**


![image](https://user-images.githubusercontent.com/88955176/180597017-25054e89-54af-473d-b72a-ee66603e6b79.png)
![image](https://user-images.githubusercontent.com/88955176/180597041-c2a5bf5c-d499-4873-b53e-e419a90f575b.png)


***

**We start creating our usual game folders**
 
![image](https://user-images.githubusercontent.com/88955176/180597157-40ecf65c-f18b-490e-875e-7dc4c61f5bc8.png)

**Now you can start dragging your pngs, characters and songs to their respectives folders**

***

## Essential files creation

**After that we need to create our essential files to make Kade Engine detect our mod stuff and push it into the game!**

***

**We create a folder called `_append`**

![image](https://user-images.githubusercontent.com/88955176/180597308-8d2f361e-68d9-4c05-aacf-9b096b2b22bb.png)

**Usage:** If you don't want to replace text files and you only want to add some content to the same files without deleting the original ones from Vanilla Kade Engine you can drag them in this folder.
<br>**Example:**

![image](https://user-images.githubusercontent.com/88955176/180597351-9f54030b-6180-435e-bdfd-58971e11b860.png)

Like I want my songs to be in Freeplay Menu, instead of dragging the freeplaylist text with original FNF ones too to the data folder outside `_append` folder, you can make your data folder inside `_append` folder and only add your custom songs. This works with every text file you want to replace from original ones.

***

**Now we need to create the polymod meta json file**

![image](https://user-images.githubusercontent.com/88955176/180597541-e07e0045-9748-4dc9-8d74-36b0045aa36b.png)

Inside this file we define our mod info.

**TEMPLATE:**

```
{
	"title": "Cool song modpack",
	"description": "This is a generic modpack.",
	"author": "Bolo more like Bozo",
	"api_version": "0.1.0",
	"mod_version": "1.0.0",
	"license": "GPLv3"
}
```

And that's it, if you did every step correctly the modpack was succesfully created and pushed to executable.

https://user-images.githubusercontent.com/88955176/180598045-a1522c21-6ac3-47a0-8b0a-137bcce36a1b.mp4


***


## LIMITATIONS
You can only add songs that has FNF difficulties (easy, normal and hard). If the song doesn't have original difficulties, freeplay won't detect the song and game will crash.

**TODO:** Custom song difficulties support.














