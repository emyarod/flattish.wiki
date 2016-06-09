If you are starting from scratch and want your subreddit to make use of the pinned topics addon, the [theme editor](http://emyarod.github.io/flattish/) has the option built in.

If you are already using flattish and wish to use this addon after the initial install, you will need to append the following lines of code to your stylesheet (depending on which addons you also plan to install).

Pinned topics can either be links (or just text) in `<p>` elements or dropdown menus in `<li>` elements. Depending on how many topics you choose to pin, you will have to style the `nth-of-type` paragraph or list item elements. For example, a topic list containing 3 links and 2 dropdown menus will look like:

```
.res-nightmode .titlebox blockquote p:nth-of-type(1) {
  background-position: -60px -120px;
}

.titlebox blockquote p:nth-of-type(2) {
  background-position: 0 0;
}

.res-nightmode .titlebox blockquote p:nth-of-type(2) {
  background-position: -60px 0;
}

.titlebox blockquote p:nth-of-type(3) {
  background-position: -60px -60px;
}

.res-nightmode .titlebox blockquote p:nth-of-type(3) {
  background-position: -120px -60px;
}

.titlebox blockquote ul:nth-of-type(1) {
  background-position: -180px -60px;
}

.res-nightmode .titlebox blockquote ul:nth-of-type(1) {
  background-position: -180px -120px;
}

.titlebox blockquote ul:nth-of-type(2) {
  background-position: 0 -180px;
}

.res-nightmode .titlebox blockquote ul:nth-of-type(2) {
  background-position: -60px -180px;
}
```

The order of your pinned topics will be determined by your sidebar markdown. To pick the background image for each pinned item, refer to the background positions for each icon:

Icon | Default position | Night mode position
---|---|---
Album | -15px -15px | -75px -15px
Notice | -135px -15px | -15px -75px
Calendar | -75px -75px | -135px -75px
Help | -15px -135px | -75px -135px
Info | -135px -135px | -195px -15px
Media | -195px -75px | -195px -135px
Shows | -15px -195px | -75px -195px

**Regardless of how many topics you which to pin, append the appropriate block of code to your stylesheet:**

* [Pinned topics](#pinned-topics)
* [Pinned topics (with large header addon)](#pinned-topics-with-large-header-addon)

#### Pinned topics

```
.res-nightmode .titlebox blockquote::after { background-color: #424242; }

.titlebox blockquote {
  position: fixed;
  top: 239px;
  left: 16px;
  border: 0;
  margin: 0 !important;
  padding: 0;
}

.titlebox blockquote ::after {
  position: absolute;
  top: 0;
  z-index: -1;
  display: block;
  height: 100%;
  width: 60px;
  content: '';
  border-radius: 2px;
  box-shadow: 0px 3px 1px -2px rgba(0, 0, 0, 0.2),
              0px 2px 2px 0px rgba(0, 0, 0, 0.14),
              0px 1px 5px 0px rgba(0, 0, 0, 0.12) !important;
  background-color: #fff;
}

.titlebox blockquote p,
.titlebox blockquote ul,
.titlebox blockquote a {
  border-top-right-radius: 2px;
  border-bottom-right-radius: 2px;
}

.titlebox blockquote p,
.titlebox blockquote ul {
  width: 60px;
  height: 60px;
  margin: 0 !important;
  overflow: hidden;
  background: url(%%stickies%%) no-repeat;
}

.titlebox blockquote p:hover {
  width: 100%;
  background-color: #00bcd4 !important;
}

.titlebox blockquote a {
  display: block;
  height: 60px;
  border-left-width: 60px;
  border-left-style: solid;
  border-left-color: transparent;
  padding: 0 16px;
  line-height: 60px;
  font-size: 14px;
  color: #fff !important;
  background-clip: padding-box;
  background-color: #616161;
}

.titlebox blockquote a:hover { color: #00bcd4 !important; }

.titlebox blockquote ul { padding: 0; }

.titlebox blockquote ul:hover {
  width: 100%;
  overflow: visible;
  background-color: #00bcd4 !important;
}

.titlebox blockquote ul li { list-style-type: none; }

.titlebox blockquote ul li a {
  border: 0;
  margin-left: 60px;
}

div.content { margin: 0 15px 0 91px; }

@media (max-resolution: 1dppx) and (min-width: 992px) {
  div.content {
    max-width: calc(100% - 503px);
    margin-left: 93px !important;
  }
}
```

#### Pinned topics (with large header addon)

```
.res-nightmode .titlebox blockquote::after { background-color: #424242; }

.titlebox blockquote {
  position: fixed;
  top: 312px;
  left: 16px;
  border: 0;
  margin: 0 !important;
  padding: 0;
}

.titlebox blockquote ::after {
  position: absolute;
  top: 0;
  z-index: -1;
  display: block;
  height: 100%;
  width: 60px;
  content: '';
  border-radius: 2px;
  box-shadow: 0px 3px 1px -2px rgba(0, 0, 0, 0.2),
              0px 2px 2px 0px rgba(0, 0, 0, 0.14),
              0px 1px 5px 0px rgba(0, 0, 0, 0.12) !important;
  background-color: #fff;
}

.titlebox blockquote p,
.titlebox blockquote ul,
.titlebox blockquote a {
  border-top-right-radius: 2px;
  border-bottom-right-radius: 2px;
}

.titlebox blockquote p,
.titlebox blockquote ul {
  width: 60px;
  height: 60px;
  margin: 0 !important;
  overflow: hidden;
  background: url(%%stickies%%) no-repeat;
}

.titlebox blockquote p:hover {
  width: 100%;
  background-color: #00bcd4 !important;
}

.titlebox blockquote a {
  display: block;
  height: 60px;
  border-left-width: 60px;
  border-left-style: solid;
  border-left-color: transparent;
  padding: 0 16px;
  line-height: 60px;
  font-size: 14px;
  color: #fff !important;
  background-clip: padding-box;
  background-color: #616161;
}

.titlebox blockquote a:hover { color: #00bcd4 !important; }

.titlebox blockquote ul { padding: 0; }

.titlebox blockquote ul:hover {
  width: 100%;
  overflow: visible;
  background-color: #00bcd4 !important;
}

.titlebox blockquote ul li { list-style-type: none; }

.titlebox blockquote ul li a {
  border: 0;
  margin-left: 60px;
}

@media (min-width: 992px) { #header-bottom-left { left: 0; } }

div.content { margin: 0 15px 0 91px; }

@media (max-resolution: 1dppx) and (min-width: 992px) {
  div.content {
    max-width: calc(100% - 503px);
    margin-left: 93px !important;
  }
}
```