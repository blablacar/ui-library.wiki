## Creation

This is even easier than creating a UI component. Start with running
```
npm run kirk icon
```

You will be prompted in your terminal
```
? What is the name of your icon? (will be suffixed with -Icon)
```

Then enter the desired name of the soon-to-be created icon (camelCase)
```
? What is the name of your icon? (will be suffixed with -Icon) test
```

If everything well, you should see something like this
```
? What is the name of your icon? (will be suffixed with -Icon) test
↳ creating /Users/baptistegios/front/ui-library/src/icon/testIconIcon.tsx...
✔ Icon generated
Updating the exports...
↳ creating /Users/baptistegios/front/ui-library/src/index.tsx...
↳ creating /Users/baptistegios/front/ui-library/src/icon/index.tsx...
↳ creating /Users/baptistegios/front/ui-library/stories/index.tsx...
✔ Global Getters regenerated
```

If you go to the `src/icon` folder, you should see your brand new icon, with its own `.tsx` file (here `testIcon.tsx`)
Also it updates automatically the export file and the story file, so you don't have to do anything else than put the `svg` code in the created `.tsx` file. Everything will be automatically exported and will also be in the Storybook if you run it locally.

Your new icon should look like that, you just have to fill the `{/* put your svg code here and update the viewbox */}` part with your `svg` code, and add any props you need.
```javascript
import React, { PureComponent } from 'react'
import cc from 'classcat'
import isEmpty from 'lodash.isempty'

import { color } from '_utils/branding'

class TestIconIcon extends PureComponent<Icon> {
  static defaultProps: Icon = {
    className: '',
    iconColor: color.icon,
    size: 24,
    title: '',
  }

  render() {
    const { className, iconColor, size, title } = this.props
    return (
      <svg
        viewBox="0 0 24 24"
        xmlns="http://www.w3.org/2000/svg"
        className={cc(['kirk-icon', className])}
        width={size}
        height={size}
        aria-hidden={isEmpty(title)}
      >
        { title && <title>{title}</title> }
        {/* put your svg code here and update the viewbox */}
      </svg>
    )
  }
}

export default TestIconIcon
```

## Deletion
Just run
```
npm run kirk deleteIcon
```
And choose your icon in the list prompted in your terminal. You'll be asked to confirm your choice and there you go, icon deleted.