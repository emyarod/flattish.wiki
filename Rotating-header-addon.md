If you are starting from scratch and want your subreddit to make use of the rotating header addon, the [theme editor](http://emyarod.github.io/flattish/) has the option built in.

If you are already using flattish and wish to use this addon after the initial install, you will need to append the following lines of code to your stylesheet (depending on which addons you also plan to install):

But first, it is helpful to understand how this addon works. The random header addon relies on an invisible input form that is tied to the logout button. This input form contains a randomly generated string, and depending on the first character of that string, a different header image will be displayed. There are 36 possible characters (a-z, 0-9), so the 36 characters have to be organized to correspond with the total number of images used. Depending on how many images you plan to rotate between, you will have to do some math to evenly assign them across the 36 possible values.

```
input[name=uh][value$="a"] ~ a::after {
  background-image: linear-gradient(to bottom, transparent 0%, rgba(0, 0, 0, 0.57) 80%), url(%%header1%%);
}

input[name=uh][value$="b"] ~ a::after {
  background-image: linear-gradient(to bottom, transparent 0%, rgba(0, 0, 0, 0.57) 80%), url(%%header2%%);
}

input[name=uh][value$="c"] ~ a::after {
  background-image: linear-gradient(to bottom, transparent 0%, rgba(0, 0, 0, 0.57) 80%), url(%%header3%%);
}

input[name=uh][value$="d"] ~ a::after {
  background-image: linear-gradient(to bottom, transparent 0%, rgba(0, 0, 0, 0.57) 80%), url(%%header4%%);
}

...
```

and so on.

Regardless of how many images you choose to rotate between, append the appropriate code block to your stylesheet:

* [Rotating header addon](#rotating-header-addon-by-itself)
* [Rotating header (with large header addon)](#rotating-header-with-large-header-addon)

#### Rotating header addon

```
input[name=uh] ~ a::after {
  position: absolute;
  top: -40px;
  right: -16px;
  z-index: -1;
  width: 1920px;
  height: 223px;
  content: '';
  pointer-events: none;
  background-attachment: scroll, fixed;
}

body::before { background-image: $scrim,url(%%header1%%); }

body.loggedin::before { display: none; }
```

#### Rotating header (with large header addon)

```
input[name=uh] ~ a::after {
  position: absolute;
  top: -40px;
  right: -16px;
  z-index: -1;
  width: 1920px;
  height: 420px;
  content: '';
  pointer-events: none;
  background-attachment: scroll, fixed;
}

body::before { background-image: $scrim,url(%%header1%%); }

body.loggedin::before { display: none; }
```