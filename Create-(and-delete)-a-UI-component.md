Now that you've read the [general guidelines](https://github.com/blablacar/ui-library/wiki/Component-guidelines) about the way we see components, let's dive into the creation of a component.

## Creation
You'll see, it's pretty easy, just run
```
npm run kirk component
```

You should get a prompt like this in your terminal
```
? What is the name of the component?
```
Then enter the desired name of the soon-to-be created component (camelCase)
```
? What is the name of the component? testComponent
```
Press `Enter` and then you get this prompt
```
? What is the name of the component? testComponent
? What kind of Component do you want? (use arrow keys)
> Class component
  Functional component
```
Once you chose the right kind for your component (I chose `Class component` here for the sake of the example), just press `Enter` and there you go. If everything went well, you should see this in your terminal 
```
? What is the name of the component? testComponent
? What kind of Component do you want? Class component
Creating the folder...
↳ creating /Users/baptistegios/front/ui-library/src/test/style.ts...
↳ creating /Users/baptistegios/front/ui-library/src/test/index.unit.tsx...
↳ creating /Users/baptistegios/front/ui-library/src/test/story.tsx...
↳ creating /Users/baptistegios/front/ui-library/src/test/index.tsx...
Updating the exports...
↳ creating /Users/baptistegios/front/ui-library/src/index.tsx...
↳ creating /Users/baptistegios/front/ui-library/src/icon/index.tsx...
↳ creating /Users/baptistegios/front/ui-library/stories/index.tsx...
✔ Global Getters regenerated
```
If you go to the `src` folder, you should see your brand new component, with its own folder containing
- `index.tsx` where you'll code your component
- `index.unit.tsx` where you'll put all unit tests
- `story.tsx` where you'll document the component, creating its own section in the Storybook
- `style.ts` where you'll put all your CSS

## Deletion
It's even easier than the creation, just run
```
npm run kirk delete
```
And choose your component in the list prompted in your terminal. You'll be asked to confirm your choice and there you go, component deleted.