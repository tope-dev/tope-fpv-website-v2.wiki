## **Sass and Parcel Bundler SETUP**

**1. Setup Sass architecture with "7-1 pattern"**
- Added correct directories for each component of styling using 7-1 pattern
- Installed sass module with **`npm install sass -D`**
- Auto compiler

**2. Setup Parcel Bundler**
- Installed Parcel Bundler module with **`npm install parcel -D`**
- Added **"dev"** and **"build"** scripts to **'package.json'** which bundles all the files in **'/dist'** directory
![image](https://user-images.githubusercontent.com/99018217/162848961-5879702b-df9f-46c8-a94f-5c12cbc74da2.png)
                                                                _Preview of the scripts in the package.json_

>Development Build rendering in terminal:
>**`npm run dev`**
>Final Build rendering in terminal:
>**`npm run build`**
- Auto compiles all **.html .css .js** files
- in **index.html** for correct stylesheets add ` <link rel="stylesheet" href="scss/styles.scss">`

## **Setup info used from**

1.  For Sass and Parcel setup: 
> [https://www.youtube.com/watch?v=wYWf2m_yzBQ&t=728s](url)
2.  How to setup Sass Architecture (partials, maps, variables, etc.)
> **29:20 - 58:45**   [https://www.youtube.com/watch?v=BEdCOvJ5RY4](url)

> [https://www.learnhowtoprogram.com/user-interfaces/building-layouts-preprocessors/7-1-sass-architecture](url)

> [https://kiranworkspace.com/sass-architecture/](url)



## **Conclusion**
- **Took 2 days** to setup correctly Sass and Parcel **for the first time**. I feel upcoming project setups will be a lot faster.
- Sass **7-1 pattern architecture** feels really good framework to work with
- Parcel combines a great out-of-the-box development experience with a scalable architecture that can take a project from just getting started to massive production application.
- Parcel "auto-compiler" **dev script** feels almost as fast as **Liveserver** and **Sass Compiler** extensions
- **build script** setups the final build **very optimized** for **final product**.
- This framework **will save me some frustration, chaos and time** in the future.
- Should have made a different branch before setting up the Sass and Parcel Bundler, but didn't expect it will take so long.
- **Merge more often.** max 250 lines of diff.
- **This is good stuff to know and use**
- **Web Pack** was also a choice, but chose to use **Parcel** for web development, as it is easier to start, but less popular than Web pack as it's the most popular bundler.


![image](https://user-images.githubusercontent.com/99018217/162849140-a4a4b336-2c26-4982-be96-83b25a2f4b04.png)
                                                            _Preview how the directory architecture looks_



