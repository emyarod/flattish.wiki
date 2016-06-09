If you are starting from scratch and want your subreddit to make use of the pinned topics addon, the [theme editor](http://emyarod.github.io/flattish/) has the option built in.

If you are already using flattish and wish to use this addon after the initial install, you will need to append the following lines of code to your stylesheet (depending on which addons you also plan to install):

Regardless of how many topics you which to pin, append the appropriate block of code to your stylesheet:

* Pinned topics
* Pinned topics (with large header addon)

#### Pinned topics

```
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
@media (min-width: 992px) { #header-bottom-left { left: 0; } }

div.content { margin: 0 15px 0 91px; }

@media (max-resolution: 1dppx) and (min-width: 992px) {
  div.content {
    max-width: calc(100% - 503px);
    margin-left: 93px !important;
  }
}
```