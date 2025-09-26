# How To Phaser

Here's a guide to getting started with Phaser

---

## 1. Install Node JS and npm

### [Download Node JS Here](https://nodejs.org/en/download)

On macOS the I'd recommend installing with nvm or the prebuilt .pkg

On Windows I'd recommend using the .msi installer

![](assets/SCR-20250926-ncai.png)

![](assets/SCR-20250926-ncis.png)

---

## 2. Creating a Phaser Game

### With Node JS and npm installed open a new terminal window and enter the following commands:

1. Run Phaser's create game script
```bash
npx @phaserjs/create-game@latest
```

- Name the project whatever you'd like (this will be the name of the root folder of your project)
- Select `Client Framework` then `react`
- Select the `Complete Project` type
- Select `TypeScript`
- Agree to Phasers anonymous data collection

2. cd into the project 
```bash
cd my-phaser-game
```

3. Install all the npm dependancies
```bash
npm i
```

4. Run the development server
```bash
npm run dev
```

This template is in the `my-phaser-game` directory in this repo.

Now go to [http://localhost:8080/](http://localhost:8080/) in your browser and open the folder you created your game in your code editor ([VS Code](https://code.visualstudio.com/download), Cursor, etc.)

From here you can start messing around with phaser
