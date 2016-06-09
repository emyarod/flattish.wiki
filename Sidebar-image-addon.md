If you are starting from scratch and want your subreddit to make use of the sidebar image addon, the [theme editor](http://emyarod.github.io/flattish/) has the option built in.

If you are already using flattish and wish to use this addon after the initial install, you will need to append the following lines of code to your stylesheet:

**Be sure to replace $sidebar-img-height with the actual height of your sidebar image**

* [Sidebar image](#sidebar-image-without-large-header)
* [Sidebar image (with large header)](#sidebar-image-with-large-header)

#### Sidebar image without large header

```
.titlebox::before {
  position: absolute;
  top: -$sidebar-img-height - 16px;
  right: -330px;
  display: block;
  height: $sidebar-img-height;
  width: 330px;
  content: '';
  border-radius: 2px;
  background: url(%%sidebar%%) center;
  box-shadow: 0px 3px 1px -2px rgba(0, 0, 0, 0.2), 0px 2px 2px 0px rgba(0, 0, 0, 0.14), 0px 1px 5px 0px rgba(0, 0, 0, 0.12) !important;
}

@media (max-resolution: 1dppx) and (min-width: 992px) {
  .titlebox::before { right: 0; }
}

.footer-parent,
.debuginfo {
  top: 223px + $sidebar-img-height + 16px;
}

.side { top: 223px + $sidebar-img-height + 16px; }
```

#### Sidebar image (with large header)

```
.titlebox::before {
  position: absolute;
  top: -$sidebar-img-height - 16px;
  right: -330px;
  display: block;
  height: $sidebar-img-height;
  width: 330px;
  content: '';
  border-radius: 2px;
  background: url(%%sidebar%%) center;
  box-shadow: 0px 3px 1px -2px rgba(0, 0, 0, 0.2), 0px 2px 2px 0px rgba(0, 0, 0, 0.14), 0px 1px 5px 0px rgba(0, 0, 0, 0.12) !important;
}

@media (max-resolution: 1dppx) and (min-width: 992px) {
  .titlebox::before { right: 0; }
}

.footer-parent,
.debuginfo {
  top: 297px + $sidebar-img-height + 16px;
}

.side { top: 297px + $sidebar-img-height + 16px; }
```