## Texturing
When texturing the environment, I tried to use as much of the custom textures as possible, as I was concerned about using to medieval textures in the base Quake wad. I wanted to stick to this modernist/brutalist aesthetic, as that was the style of architecture that I based by level off of. However in the later sections I did end up using a lot of the Quake textures, as it helped make a better contrast between what would be the public image of the company, vs the secret dark underbelly of it all. I also had some textures for more prop elements, like magazines, vending machines, computers, etc. This was where my time constraints and scope of the level became an issue. While I was able to make basic props and such, and all the texturing is done, I feel like having the extra time to add in small details would have made the the level more immersive. There a lot of wads for décor that I wasn't able to use, so most of the detail is reserved for the first area.

## Glass.wad
One of the biggest road bumps when dealing with textures. I knew from the beginning I wanted to have glass walls that would hint at next areas, as it fit the idea of this level being a cooperate office. When doing my initial wad search, I could not find any transparent glass textures. I researched for weeks on how it could be done, as Quake does support transparent brushes, i.e. the water. After a while I came to the realization that I had to make my own texture. Since all I needed to do for a glass texture was add in some lines that represent the shine of the glass, the trouble was more so in the fact of telling the renderer that it was transparent. To create the texture I used the program Wally (link in [Credits](https://github.com/sonkiboy/RIP-INC/wiki/Credits) page) to make the texture. From my research, the last color in the Quake pallet, index 255, is a faded pink looking color used to represent transparent pixels. However, just putting it into Trenchbroom lead to nothing, as after hours of trouble shooting and trying to dig into source code, I realized that the only way to render the pink color as transparent is to put a "{" at the start of the name.
![image](https://github.com/sonkiboy/RIP-INC/assets/116220024/8031bbee-79dc-4775-8091-575c151e335d)
![image](https://github.com/sonkiboy/RIP-INC/assets/116220024/bc31e323-7aba-4866-91e5-da7353052c2c)
After I got it to render transparent, I noticed some issues about how the engine renders a level. When a transparent brush touches another brush, the player is able to see through the area where the two brushes touch. Some computers also would also not render the brushes on the other side, as as far the rendering engine knows, the player can't see surfaces blocked by a brush, it can't account for transparency. To work around both these issues, I created a 1 pixel/Quake unit sized gap between the glass and any other brush, which prevented the player from looking through the map, and made the renderer show any brushes behind it.

## Lighting
Lighting was one of the final things I did, and it honestly changed my view of how I wanted the mood of the level to go. As I started lighting the main lobby, The bright skylight created a high contrast effect that I fell in love with. The moody and dim areas created a very scary atmosphere that I fell in love with. However I tried my best to avoid areas being too dark, as I didn't spend all this time texturing for it to go unseen! Joking aside the player does need to see, and I already knew there was confusion in navigating the map even in full bright. I kept a rule of always using lights around buttons, doors and doorways, and combat areas. 

![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/1a3fda8b-704b-44bf-824d-3569ed4decfa)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/490abab5-d0ae-4173-bf83-6b7ac00c82a7)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/bdd1f3a0-6e30-48b3-aff4-909bc697dc25)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/69d3ce86-3cb0-447e-b51b-b09aacf7b55e)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/a3b7879e-03a2-4b87-88b0-b334bbaf8e89)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/c134a41a-02f0-455a-bb2d-b115d3123eae)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/125bc9b7-52a5-4495-a973-08227a188632)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/e0a92a27-a881-4300-8d35-7af652f7f656)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/a22b85a9-4a22-4c27-8a97-0dd40d2fb1e1)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/1dbe04af-63c2-49b9-a645-288db4292776)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/1e75d825-538b-411f-b42e-7c76d0ebe311)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/7bca3bc7-eff3-4c86-842b-aaee9dfa12cc)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/e807ce06-e828-4fed-9a82-0c31ddb2b84c)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/74d8589e-5085-45c8-b9b2-0d85e7f685aa)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/d74e5a9f-20be-486a-9ef8-30df8b896ce2)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/4c90eb12-2c9d-4c40-829c-dbd885477255)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/e1565b84-b178-4b19-905a-baf37cce028d)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/17dbf708-6e59-402a-9ca3-395e777372ea)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/c141df98-1ab0-49a5-9859-293dcfbe9ce4)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/2090df38-596b-49e5-9b9e-d7ec36f02f1c)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/3c206db0-ccd2-4061-9b48-5125c9cc7264)
![image](https://github.com/sonkiboy/SPLD-Quake/assets/116220024/ec101727-ca04-43b7-bb1c-bbab90513eb8)
