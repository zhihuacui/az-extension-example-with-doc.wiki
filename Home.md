Disclaimer
The information provided by the current article are valid at 2024-05-26, and may be subject to change in case of updates on the frameworks/tools/libraries used to accomplish the article goal.

Intro
Creating a new extension for Azure DevOps is tricky. If you follow guidelines described by [Microsoft Official Documentation](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flearn%2Emicrosoft%2Ecom%2Fen-us%2Fazure%2Fdevops%2Fextend%2Fget-started%2Fnode%3Fview%3Dazure-devops&urlhash=pr32&trk=article-ssr-frontend-pulse_little-text-block) you will see that it's still tied to the legacy [VSS.SDK](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Fgithub%2Ecom%2FMicrosoft%2Fvss-web-extension-sdk&urlhash=MduF&trk=article-ssr-frontend-pulse_little-text-block), while the best practice right now is to use the new [Azure Devops SDK](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Fgithub%2Ecom%2FMicrosoft%2Fazure-devops-extension-sdk&urlhash=gcmc&trk=article-ssr-frontend-pulse_little-text-block) with the brand new [Formula Design System](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Fdeveloper%2Emicrosoft%2Ecom%2Fen-us%2Fazure-devops%2Fdevelop%2Fextensions&urlhash=D13i&trk=article-ssr-frontend-pulse_little-text-block) already embedded.

Formula Design System is based on [React](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Freact%2Edev%2F&urlhash=fAs5&trk=article-ssr-frontend-pulse_little-text-block) components. Online there are several examples of ready-to-use-sample-extension-projects, a lot of them using [TypeScript](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Fwww%2Etypescriptlang%2Eorg%2F&urlhash=m_Im&trk=article-ssr-frontend-pulse_little-text-block) as base language, but no article whatsoever that describes, step by step, how to set up from scratch a new Azure DevOps extension project leveraging such frameworks.

There are several manual steps required to create from scratch a working project, each one needed for a specific purpose, and my intent here is to explain not only which steps to execute, but also why those step are required.

Kudos to [Tobias Fenster](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Ftobiasfenster%2Eio%2Fdevelop-azure-devops-extensions&urlhash=cv3u&trk=article-ssr-frontend-pulse_little-text-block) for the useful article and sample.

Prerequisites
To work on this sample, you should have NodeJS installed on the local machine. To edit project file my preference goes to VSCode.

Let's start
Create the hosting folder
First of all, start creating a new folder that will contain your extension source files and move into that folder:

```
cd c:\sources
md azure-devops-extension-sample
cd azure-devops-extension-sample
```        
In this directory, initialize a new NPM package manifest.
```
npm init -y
        
A package.json file will be created with the following content

{
  "name": "azure-devops-extension-sample",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```        
This file is used to describe to NodeJS the dependencies of the package we are building, and the instruction to perform the build, package and publish.

Now it's time to install the frameworks/libraries/tools needed by our extension project.

Install the required libraries
Let's start adding the azure devops sdk libraries:

npm install azure-devops-extension-api --save
npm install azure-devops-extension-sdk --save
npm install azure-devops-ui --save        
The azure-devops-extension-api package allows to interact with Azure DevOps REST API using a strongly typed class library.

The azure-devops-extension-sdk package allows to interact with Azure DevOps page context and object model.

The azure-devops-ui package allows to use the new Formula Design System components, controls and styles.

After that, let's install react and react-dom. Please note that the current supported version for azure-devops-ui is 16.8.1, so you need to force the version while installing.

npm install react@16.14.0 --save
npm install react-dom@16.14.0 --save        
If you don't force the version, you'll get an error while installing react-dom.

Article content
End of the mandatory libraries. Right now your package.json file should look like this:

{
  "name": "azure-devops-extension-sample",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "azure-devops-extension-api": "^4.237.0",
    "azure-devops-extension-sdk": "^4.0.2",
    "azure-devops-ui": "^2.238.0",
    "react": "^16.14.0",
    "react-dom": "^16.14.0"
  }
}        
Now we need to start declaring the dependencies we'll use to create and build the project. Those dependencies will not be shipped as part of the deliverable.

Let's start with typescript, that's the language that we'll use to create our customizations.

npm install typescript --save-dev        
Then we'll need react and react-dom types to have a reference while building our code:

npm install @types/react --save-dev
npm install @types/react-dom --save-dev        
We also want to use SASS to build our CSS stylesheets, so let's add

npm install sass --save-dev        
React/Typescript (.TSX) files need to be compiled to JS in order to be run in the browser, we will see how to run the build process in a while. Un the meantime, let's start installing all the tools required to build our package:

npm install @types/node --save-dev
npm install webpack --save-dev
npm install webpack-cli --save-dev
npm install base64-inline-loader --save-dev
npm install css-loader --save-dev
npm install file-loader --save-dev
npm install sass-loader --save-dev
npm install style-loader --save-dev
npm install ts-loader --save-dev
npm install rimraf --save-dev
npm install copy-webpack-plugin --save-dev        
Those package are required to:


use webpack do build our TSX classes into JS code (`@types/node`, webpack, webpack-cli)
include in our build the resources required by our project (`base64-inline-loader`, css-loader, file-loader, sass-loader, style-loader, ts-loader)
move the compiled files in the output directory (`rimraf`, copy-webpack-plugin)
We also want to be able to run and test locally our package. We'll include webpack-dev-server package for this purpose

npm install webpack-dev-server --save-dev        
Last but not least, we need to install tfx-cli, the tool that can be used to package and publish our extension to the Visual Studio Marketplace.

You can install it globally, via

npm install tfx-cli --global        
or locally, via

npm install tfx-cli --save-dev        
Both will work for our purpose. In the rest of the article, we'll assume it to be installed locally.

The package setup is completed, your package.json file should look like this

{
  "name": "azure-devops-extension-sample",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "azure-devops-extension-api": "^4.237.0",
    "azure-devops-extension-sdk": "^4.0.2",
    "azure-devops-ui": "^2.238.0",
    "react": "^16.14.0",
    "react-dom": "^16.14.0"
  },
  "devDependencies": {
    "@types/node": "^20.12.12",
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "base64-inline-loader": "^2.0.1",
    "copy-webpack-plugin": "^12.0.2",
    "css-loader": "^7.1.2",
    "file-loader": "^6.2.0",
    "rimraf": "^5.0.7",
    "sass": "^1.77.2",
    "sass-loader": "^14.2.1",
    "style-loader": "^4.0.0",
    "tfx-cli": "^0.17.0",
    "ts-loader": "^9.5.1",
    "typescript": "^5.4.5",
    "webpack": "^5.91.0",
    "webpack-cli": "^5.1.4",
    "webpack-dev-server": "^5.0.4"
  }
}        
Let's move forward on creating our extension.

Create the manifest file
The extension structure and content is described by a JSON manifest file. We need to create an extension manifest file named vss-extension.json at the root of the extension directory with the following content:

{
    "manifestVersion": 1,
    "id": "<id>",
    "name": "<name>",
    "publisher": "<publisher>",
    "version": "0.0.1",
    "description": "<description>",
    "public": false,
    "categories": ["Azure Repos"],
    "targets": [
        {
            "id": "Microsoft.VisualStudio.Services"
        }
    ],
    "demands": [
        "api-version/3.0"
    ],
    "scopes": [],
    "contributions": [],
    "files": []
}        
[The manifest file structure is described here](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flearn%2Emicrosoft%2Ecom%2Fen-us%2Fazure%2Fdevops%2Fextend%2Fdevelop%2Fmanifest%3Ftoc%3D%252Fazure%252Fdevops%252Fmarketplace-extensibility%252Ftoc%2Ejson%26view%3Dazure-devops&urlhash=AdWg&trk=article-ssr-frontend-pulse_little-text-block). We won't describe all the metadata and the possible configurations, you can take a look at [Contribution model](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flearn%2Emicrosoft%2Ecom%2Fen-us%2Fazure%2Fdevops%2Fextend%2Fdevelop%2Fcontributions-overview%3Ftoc%3D%252Fazure%252Fdevops%252Fmarketplace-extensibility%252Ftoc%2Ejson%26view%3Dazure-devops&urlhash=JLt3&trk=article-ssr-frontend-pulse_little-text-block).

In the above file, the parts in <> are variables you need to change with your own info.


<id>: is the unique identifier of the extension for the Azure DevOps marketplace. We suggest to use an unique name in the form <publisher-name>.<name-of-the-tool>-dev. The .dev extension is useful to identify the package deployed on the marketplace for development and test purpose. Will be removed when we'll deploy the package for public use. It may only include letters, numbers, underscores, or dashes.
<name>: the name of the extension, that will be shown in the Azure DevOps marketplace.
<publisher name>: the name of the publisher you will use to deploy the package on Azure DevOps marketplace. You can leave it blank for now, o put a generic name there. We'll see how to fill that field in the "Deploy" section of this tutorial.
Just a word on a few relevant nodes:


manifestVersion: should be fixed to 1, is used by the platform and should never be changed
version: is the package version. In this tutorial we'll see how to auto-increment the revision number in each build (major and minor is left to the developer). You can also choose to set the version manually. We will talk about it in the "Build" section of this tutorial.
public: should be set to false when the package is in development, and to true when we want to make the package open to the public. Private packages should be manually shared with the orgs we want to use the extensions. More info on this topic in the "Deploy" section of this tutorial.
scopes: An array of authorization scopes (strings) listing permissions required by your extension. It's used to declare the capabilities you need, and request approval while installing the extension.
contributions: here we need to declare the contributions we want to plug in Azure DevOps with our extension
files: here we need to declare all the files
It is important to create an icon for our package. Icon should be an image file (we'll use a .png) with 128x128 in size.

Let's create the subfolder that will contain the icon (`/static/images`)

md static
cd static
md images        
And place there the image we want to use as logo (logo.png).

Than you can update the vss-extension.json adding the icons node, and updating the files section including the static folder and subfolders

{
    ...    
    "icons": {
        "default": "static/images/logo.png"
    },
    ...
    files: [
        {
	    "path": "static",
	    "addressable": true
	}
    ]
}        
Create our first contribution (Hub)
We want to create a custom page to be added in the navigation menù of azure devops.

We want to keep the source code of this specific contribution in a dedicated subfolder in order to avoid conflicts with the other contributions that we'll add to our package.

Let's start creating the source code folder:

md src
cd src
md home        
We would create a folder structure similar to this one:

root
+-- node_modules
+-- src
 |   +-- home
 +-- static
|    +-- images
+-- package-lock.json
+-- package.json
+-- vss-extension.json        
In the src folder we will put the scss and tsx files that will be generically availabe to all our contributions.

In the src/home folder we will place the html and tsx files of our first contribution.

Each html page we want to implement as contribution should follow the naming convention /src/<name>/<name>.html. This convention will be used while creating the Typescript build via webpack. We'll talk about it in the Build section of this tutorial.

Let's create our Home.html page that will host our first React based page.

<html xmlns="http://www.w3.org/1999/xhtml" lang="en">
	<head>
		<meta charset="utf-8">
		<title>Home</title>
	        <meta name="viewport" content="width=device-width, initial-scale=1.0">
	</head>
	<body>
        <div id="root"></div>
        <script type="text/javascript" src="home.js" charset="utf-8"></script>

	</body>
</html>        
it refers a generic home.js javascript file that doesn't actually exists right now. It will be generated by our build process.

Let's creating the corresponding Home.tsx TypeScript file that will initialize the React application hosted by the home.html page.

We will define an HomePage React component with no state or props, and we'll use azure-devops-ui controls to render an [Header](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Fdeveloper%2Emicrosoft%2Ecom%2Fen-us%2Fazure-devops%2Fcomponents%2Fheader&urlhash=k_Fc&trk=article-ssr-frontend-pulse_little-text-block) and a [Card](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Fdeveloper%2Emicrosoft%2Ecom%2Fen-us%2Fazure-devops%2Fcomponents%2Fcard&urlhash=K7Si&trk=article-ssr-frontend-pulse_little-text-block) with a sample content.

As [described here](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Fgithub%2Ecom%2FMicrosoft%2Fazure-devops-extension-sdk%23initialize-the-sdk&urlhash=4CGE&trk=article-ssr-frontend-pulse_little-text-block), you should also call SDK.init(); in the componentDidMount() function in order to notify Azure DevOps platform about the correct load of our component

import * as React from "react";
import { Header, TitleSize } from "azure-devops-ui/Header";
import { Page, IPageProps, Orientation } from "azure-devops-ui/Page";
import { Card } from "azure-devops-ui/Card";
import { IHeaderCommandBarItem } from "azure-devops-ui/HeaderCommandBar";
import * as SDK from "azure-devops-extension-sdk";
import "azure-devops-ui/Core/override.css";


export class HomePage extends React.Component<{}, {}> {
    public componentDidMount() {
        SDK.init();
    }

    public render() : JSX.Element {
        return (
            <div style={{width:"100%"}}>
                <Header title="My first extension" titleSize={TitleSize.Large}/>
                <div className="page-content flex-grow" style={{marginTop: "20px", marginLeft: "20px", marginRight: "20px"}}>
                    <Card>Page content</Card>
                </div>
            </div>
        );
    }
}
export default HomePage;        
Now we need to wire up the react component in the html page in order to render it. Let's create two files in the /src folder: Common.scss for styles, and Common.tsx to host the code that wires up the react component to the page:

Common.scss

@import "node_modules/azure-devops-ui/Core/_platformCommon.scss";
#root {
    height: 100%;
    width: 100%;
    display: flex;
}

body {
    background-color: $neutral-2;
}

.page-content {
    background-color: $neutral-0;
}        
Common.tsx

import "es6-promise/auto";
import * as React from "react";
import * as ReactDOM from "react-dom";
import "./Common.scss";

export function showRootComponent(component: React.ReactElement<any>) {
    ReactDOM.render(component, document.getElementById("root"));
}        
Then let's update Home.tsx with the following

Recommended by LinkedIn
Cloud Native: The Future of Application Development
Cloud Native: The Future of Application Development
Jon Bonso  1 year ago
Azure Artifacts
Azure Artifacts
Ankit Ranjan (DevOps Engineer)  7 months ago
DevOps Project - 12 (Step-by-step Implementation)
DevOps Project - 12 (Step-by-step Implementation)
Chetan R  1 year ago
import { showRootComponent } from "../Common";
...

export class HomePage extends React.Component<{}, {}> {
	...
}

export default HomePage;

showRootComponent(<HomePage />);        
Now everything is up and wired. You can update the ui using the HomePage component, import additional components and build your custom logic the way you want.

Next step let's build it and try to run it locally!

Build
In order to run our extension locally, or package our extension to be deployed in the Azure DevOps marketplace, we need to compile the TSX files to generate a full fledged React app. Let's assume we want our compiled files to be placed in the /dist folder under our root. We need to instruct webpack on how to build the solution and run a local webserver.

We can do it using a webpack.config.js placed in the root folder of our package.

Create webpack.config.js
The webpack.config.js should contain the following:

const path = require("path");
const fs = require("fs");
const CopyWebpackPlugin = require("copy-webpack-plugin");
const entries = {};
const srcDir = path.join(__dirname, "src");

fs.readdirSync(srcDir)
  .filter(dir => fs.statSync(path.join(srcDir, dir)).isDirectory())
  .forEach(dir => (entries[dir] = "./" + path.join("src", dir, dir)));

module.exports = {
  target: "web",
  entry: entries,
  output: {
    filename: "[name]/[name].js",
  },
  devtool: "inline-source-map",
  devServer: {
    server: {
      type: "https"
    },
    port: 3000,
    static: {
        directory: path.join(__dirname, "dist"),
    }
  },
  resolve: {
    extensions: [".ts", ".tsx", ".js"],
    alias: {
      "azure-devops-extension-sdk": path.resolve(
        "node_modules/azure-devops-extension-sdk"
      )
    }
  },
  stats: {
    warnings: false
  },
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: "ts-loader"
      },
      {
        test: /\.scss$/,
        use: [
          "style-loader",
          "css-loader",
          "azure-devops-ui/buildScripts/css-variables-loader",
          "sass-loader"
        ]
      },
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"]
      },
      {
        test: /\.woff$/,
        use: [
          {
            loader: "base64-inline-loader"
          }
        ]
      },
      {
        test: /\.html$/,
        use: "file-loader"
      }
    ]
  },
  plugins: [new CopyWebpackPlugin({
    patterns: [
        { from: "**/*.html", context: "src" }
    ]
  })]
};        
If you're not interested in the internals of the webpack.config.js file, you can skip the following part and move directly to the next section.

If you stayed here, it means you're interested on the internals, so Kudos to you! Let's explain it step by step. The js file is a mix between a configuration file and a configuration script.

The first part is used to reference the required external dependencies:

const path = require("path");
const fs = require("fs");
const CopyWebpackPlugin = require("copy-webpack-plugin");        
The next part initializes the entries dictionary with the list of react apps we are going to compile, assuming that each react app is placed in a separate folder under /src, which name is the name of the app. The value of the dictionary will be /src/appname/appname.

const entries = {};
const srcDir = path.join(__dirname, "src");

fs.readdirSync(srcDir)
  .filter(dir => fs.statSync(path.join(srcDir, dir)).isDirectory())
  .forEach(dir => (entries[dir] = "./" + path.join("src", dir, dir)));        
In our example, the entries object will assume the following structure:

{
    "home": "./src/home/home"
}        
Then we'll have the module.exports section, that contain the actual webpack configuration.

The first part is used to instruct webpack about the output we want to produce, and to tell him to generate a single JS file for each entry, called like the name of the entry (home, in our case). This instructs the system to generate the output file /dist/home/home.js. We don't need to specify /dist the compile output goes there by default.

module.exports = {
  target: "web",
  entry: entries,
  output: {
    filename: "[name]/[name].js",
  },
  devtool: "inline-source-map",        
The next part is used to configure the properties of the webserver that will be used to run our custom page locally. We tell him to run in https (required by Azure DevOps if you want to deploy a package that points to your local files, more info on this in the "Deploy" section), on port 3000, and fetch sources from the /dist folder.

  devServer: {
    server: {
      type: "https"
    },
    port: 3000,
    static: {
        directory: path.join(__dirname, "dist"),
    }
  },        
Next, we instruct webpack on how to resolve and compile .tsx files:

  resolve: {
    extensions: [".ts", ".tsx", ".js"],
    alias: {
      "azure-devops-extension-sdk": path.resolve(
        "node_modules/azure-devops-extension-sdk"
      )
    }
  },
  stats: {
    warnings: false
  },        
And which modules to use to manage other file types, such as scss, css, woff (fonts) and embedd them in the compiled js file.

  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: "ts-loader"
      },
      {
        test: /\.scss$/,
        use: [
          "style-loader",
          "css-loader",
          "azure-devops-ui/buildScripts/css-variables-loader",
          "sass-loader"
        ]
      },
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"]
      },
      {
        test: /\.woff$/,
        use: [
          {
            loader: "base64-inline-loader"
          }
        ]
      },
      {
        test: /\.html$/,
        use: "file-loader"
      }
    ]
  },        
At last, we use the CopyWebpackPlugin to copy the HTML files from the /src folder to the output /dist folder

  plugins: [new CopyWebpackPlugin({
    patterns: [
        { from: "**/*.html", context: "src" }
    ]
  })]
};        
This config file will be used while building our extension.

Create tsconfig.json
In order to build typescript files, you also need to add a file called tsconfig.json to the root of your project, with the following content.

{
	"compilerOptions": {
		"target": "es5",
		"lib": ["es5", "es6", "dom"],
		"jsx": "react",
		"experimentalDecorators": true,
		"emitDecoratorMetadata": true,
		"module": "commonjs",
		"moduleResolution": "node",
		"esModuleInterop": true,
		"forceConsistentCasingInFileNames": true,
		"strict": true,
		"noImplicitAny": true,
		"noImplicitThis": true,
		"skipLibCheck": true
	}
}        
This tsconfig.json file configures the TypeScript compiler with specific options to cater to a project that likely involves modern JavaScript, React, and potentially uses decorators.


target: "es5" --> Compiles TypeScript code down to ECMAScript 5, ensuring compatibility with older browsers.
lib: ["es5", "es6", "dom"] --> Includes type definitions for ES5, ES6, and DOM APIs, providing support for features from these versions and browser-specific objects.
jsx: "react" --> Enables JSX syntax and transforms it into React-compatible code, making this suitable for React projects.
experimentalDecorators: true --> Enables support for experimental decorator syntax, often used in frameworks like Angular or when using libraries that support decorators.
emitDecoratorMetadata: true --> Emits additional type metadata for decorators, useful in dependency injection frameworks.
module: "commonjs" --> Uses the CommonJS module system, which is standard for Node.js projects.
moduleResolution: "node" --> Uses Node's module resolution strategy, allowing the compiler to find modules in a Node.js-like manner.
esModuleInterop: true --> Ensures compatibility between CommonJS and ES modules, allowing for default imports from CommonJS modules.
forceConsistentCasingInFileNames: true --> Enforces consistent casing in file names, which helps prevent issues related to case sensitivity, especially on case-insensitive file systems.
strict: true --> Enables all strict type-checking options, which includes noImplicitAny, noImplicitThis, strict null checks, and more, enforcing a high level of type safety.
noImplicitAny: true --> Disallows variables with an implied any type, forcing explicit type declarations.
noImplicitThis: true --> Ensures this expressions are typed, preventing unintended errors in this context usage.
skipLibCheck: true --> Skips type checking of all declaration files (.d.ts), speeding up the compilation process.
Update package.json with build scripts
In order to build our extension, we need to add the following scripts into the scripts node of the package.json file.

"scripts": {
    "clean": "rimraf ./dist",
    "compile": "npm run clean && webpack --mode development",
    "start": "webpack-dev-server --mode development"
}        
The first script can be run via

npm run clean        
and basically removes all the content from the ./dist folder. It uses rimraf, that we declared as our dependency in the first step of this tutorial.

The second script can be run via

npm run compile        
and basically runs webpack to compile our app and generate the outputs in the /dist folder.

The third one can be run via

npm run start        
And should be used to run the webserver and test it locally.

After saving the changes of the package.json file, open a PowerShell prompt, move in the root folder, and type:

npm run compile
npm run start        
You can now open a browser, type [https://localhost:3000/home/home.html](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flocalhost%3A3000%2Fhome%2Fhome%2Ehtml&urlhash=N1ZI&trk=article-ssr-frontend-pulse_little-text-block) and take a look at the result!



Article content


Please note that while the webserver is running, you can still update the .tsx file and save: everything will be compiled again on-the-fly and the page will be automatically refreshed to show the changes.

If you want to stop the webserver, you can type CTRL^C in the console and confirm with Y.

Article content


Deploy
The whole process to package and deploy our extension [is documented here](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flearn%2Emicrosoft%2Ecom%2Fen-us%2Fazure%2Fdevops%2Fextend%2Fpublish%2Foverview%3Ftoc%3D%252Fazure%252Fdevops%252Fmarketplace-extensibility%252Ftoc%2Ejson%26view%3Dazure-devops&urlhash=J6UH&trk=article-ssr-frontend-pulse_little-text-block).

First of all you need to create a Publisher on the [Visual Studio Marketplace Publishing Portal](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Fmarketplace%2Evisualstudio%2Ecom%2Fmanage%2Fcreatepublisher%3FmanagePageRedirect%3Dtrue&urlhash=sKLX&trk=article-ssr-frontend-pulse_little-text-block), as described in the article linked above.

Then we need to update our vss-extension.json setting the publisher node with the same unique ID specified in the publishing portal.

{
    ...
    "publisher": "neronotte",
    ...
}        
Once the publisher is set, we should also:


include in the package the files placed in the /dist folder by the build
declare the contributions we want to add
In the following way ([more info on the manifest structure can be found here](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flearn%2Emicrosoft%2Ecom%2Fen-us%2Fazure%2Fdevops%2Fextend%2Fdevelop%2Fmanifest%3Ftoc%3D%252Fazure%252Fdevops%252Fmarketplace-extensibility%252Ftoc%2Ejson%26view%3Dazure-devops&urlhash=AdWg&trk=article-ssr-frontend-pulse_little-text-block), [here](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flearn%2Emicrosoft%2Ecom%2Fen-us%2Fazure%2Fdevops%2Fextend%2Fdevelop%2Fstatic-content%3Ftoc%3D%252Fazure%252Fdevops%252Fmarketplace-extensibility%252Ftoc%2Ejson%26view%3Dazure-devops&urlhash=m_DQ&trk=article-ssr-frontend-pulse_little-text-block) and [here](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flearn%2Emicrosoft%2Ecom%2Fen-us%2Fazure%2Fdevops%2Fextend%2Fdevelop%2Fcontributions-overview%3Ftoc%3D%252Fazure%252Fdevops%252Fmarketplace-extensibility%252Ftoc%2Ejson%26view%3Dazure-devops&urlhash=JLt3&trk=article-ssr-frontend-pulse_little-text-block))

{
    ...
    "contributions": [
      {
        "id": "home-page",
        "type": "ms.vss-web.hub",
        "targets": [
            "ms.vss-work-web.work-hub-group"
        ],
        "properties": {
            "name": "My first extension",
            "uri": "dist/home/home.html"
        }
      }
    ],
    "files": [
      {
        "path": "dist",
        "addressable": true
      },
      {
        "path": "static",
        "addressable": true
      }
    ]
}        
Create the package
The extension package is a .vsix file that can be published on the Visual Studio Marketplace, and contains all the required customization files.

The package can be built manually, or scripting the command with npm. Let's use the second approach.

Update the scripts node of the package.json file adding the following line

"scripts": {
    "clean": "rimraf ./dist ./out",
    ...
    "package": "npm run compile && tfx extension create --manifest-globs vss-extension.json --output-path out --rev-version",
    ...
},        
It runs the compile script and, if completed successfully, uses the tfx extension create command to build our package.

The --output-path argument tells the command to generate the .vsix file in the ./out folder, under the root. In order to clean the ./out folder we've also changed the "clean" script as described above.

The --rev-version arguments tells the command to automatically update the revision number of the "version" node of vss-extension.json before creating the package.

Now you can run

npm run package        
To generate the package file, ./out/<package id>-<version>.vsix (in my case, ./out/neronotte.my-first-extension-dev-0.0.1.vsix).

Publish the package
The process of publishing a package on the Visual Studio Marketplace can be done manually, using the [process described here](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flearn%2Emicrosoft%2Ecom%2Fen-us%2Fazure%2Fdevops%2Fextend%2Fpublish%2Foverview%3Ftoc%3D%252Fazure%252Fdevops%252Fmarketplace-extensibility%252Ftoc%2Ejson%26view%3Dazure-devops%23publish-your-extension&urlhash=XL0v&trk=article-ssr-frontend-pulse_little-text-block), or via command line.

Let's focus on the second approach.

First of all, log in into one of your Azure DevOps organizations with the same user you used to create the publisher, and [generate a Personal Access Token as described here](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flearn%2Emicrosoft%2Ecom%2Fen-us%2Fazure%2Fdevops%2Fextend%2Fpublish%2Fcommand-line%3Ftoc%3D%252Fazure%252Fdevops%252Fmarketplace-extensibility%252Ftoc%2Ejson%26view%3Dazure-devops%23create-a-personal-access-token&urlhash=TKdg&trk=article-ssr-frontend-pulse_little-text-block).

Once you have it, add the following script in the scripts node of the package.json file:

"scripts": {
	...
	"publish": "npm run package && tfx extension publish --manifest-globs vss-extension.json --output-path out --token <your personal access token>",
	...
},        
!!! WARNING !!!: generally speaking IS NOT A BEST PRACTICE to include the personal access token in a configuration file. You should always provide it manually or read it from a secure storage. This approach is suggested only for the sake of this sample tutorial.
Now you can run

npm run publish        
To deploy your extension to the marketplace!

Share and install your extension
In order to test your extension in your personal Azure DevOps org before making it available to "public", you need to share it with the org.

There is a nice tutorial [on how to share and install the extension on the [official Microsoft site](https://www.linkedin.com/redir/redirect?url=https%3A%2F%2Flearn%2Emicrosoft%2Ecom%2Fen-us%2Fazure%2Fdevops%2Fextend%2Fpublish%2Foverview%3Ftoc%3D%252Fazure%252Fdevops%252Fmarketplace-extensibility%252Ftoc%2Ejson%26view%3Dazure-devops%23share-your-extension&urlhash=fRPl&trk=article-ssr-frontend-pulse_little-text-block).