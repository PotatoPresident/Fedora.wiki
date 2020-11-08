# Creating Custom Hats

## Setup
Hats are created using [BlockBench](https://blockbench.net/). It is recommended to install it, but you can also use the web app.

## Creating The Model
1. Hats are stored as block models, so create a new `Java Block Model`

![](https://i.imgur.com/bc9AdsJ.png)

2. Name the file in all lowercase without any spaces. This will be the hats ID

![](https://i.imgur.com/BH6yci8.png)

3. Create the model and textures, tutorials on how to use blockbench can be found online

![](https://i.imgur.com/g8Kkc2D.png)

## Textures
In order for your textures to work, you have to do a few things.
1. Right click your texture file and click `Properties`.

![](https://i.imgur.com/11qVi0G.png)

2. Set the `Folder` to `block`
3. Set the `Namespace` to `fedora`

![](https://i.imgur.com/2i6st9e.png)

## Viewing

### In Blockbench
To view your hat in blockbench, click `display` in the top right, then set the slot to `Head`.
Then change the `Translation` & `Scale` to these values:

![](https://i.imgur.com/3lRWkcj.png)

You can also save that to a preset if you want.

### In Game
To view your hat in game, export/save your model json and texture png.

Navigate to your minecraft `config` folder then open the `fedora` folder then the `hats` folder.

Place your hat model json file in the `models` folder, and your texture png file in the `textures` folder.

Run the game!

![](https://i.imgur.com/dT78lXv.png)