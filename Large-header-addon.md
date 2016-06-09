If you are starting from scratch and want your subreddit to make use of the large header addon, the [theme editor](http://emyarod.github.io/flattish/) has the option built in.

If you are already using flattish and wish to use this addon after the initial install, you will need to append the following lines of code to your stylesheet (depending on which addons you also plan to install):

* [Large header addon (by itself)](#large-header-addon-by-itself)
* [Large header (with pinned topics)](#large-header-with-pinned-topics)
* [Large header (with rotating header)](#large-header-with-rotating-header)
* [Large header (with sidebar image)](#large-header-with-sidebar-image)

#### Large header addon (by itself)

```
div.content { top: 297px; }

.footer-parent,
.debuginfo {
  top: 297px;
}

#header-bottom-left { top: 172px; }

@media (min-width: 992px) { #header-bottom-left { left: 48px; } }

@media (min-width: 1200px) { #header-bottom-left { top: 245px; } }

.side { top: 297px; }

body::before { height: 420px; }
```

#### Large header (with pinned topics)

```
.titlebox blockquote { top: 312px; }

div.content { top: 297px; }

.footer-parent,
.debuginfo {
  top: 297px;
}

#header-bottom-left { top: 172px; }

@media (min-width: 992px) { #header-bottom-left { left: 0; } }

@media (min-width: 1200px) { #header-bottom-left { top: 245px; } }

.side { top: 297px; }

body::before { height: 420px; }
```

#### Large header (with rotating header)

```
div.content { top: 297px; }

.footer-parent,
.debuginfo {
  top: 297px;
}

input[name=uh] ~ a::after { height: 420px; }

#header-bottom-left { top: 172px; }

@media (min-width: 992px) { #header-bottom-left { left: 48px; } }

@media (min-width: 1200px) { #header-bottom-left { top: 245px; } }

.side { top: 297px; }

body::before { height: 420px; }
```

#### Large header (with sidebar image)

**Be sure to replace `$sidebar-img-height` with the actual height of your sidebar image**

```
div.content { top: 297px; }

.footer-parent,
.debuginfo {
  top: 297px + $sidebar-img-height + 16px;
}

#header-bottom-left { top: 172px; }

@media (min-width: 992px) { #header-bottom-left { left: 48px; } }

@media (min-width: 1200px) { #header-bottom-left { top: 245px; } }

.side { top: 297px + $sidebar-img-height + 16px; }

body::before { height: 420px; }
```