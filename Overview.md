# Overview

With LEAN Theme we aim to facilitate the development of a WordPress theme using the principles of [Atomic Design](http://bradfrost.com/blog/post/atomic-web-design/). The philosophy is to build your front-end once using [Pattern Lab](demo.patternlab.io) then reference the same code from WordPress.

## LEAN Overview Diagram

This diagram paints the picture of what was described above.

![LEAN Theme Overview Diagram](http://snaps.getmoxied.net/1v2T1N2Y1w2e/LEAN%20Theme%20Overview.png)


## Component Structure

All this is achieved by integrating Pattern Lab into our WordPress theme. The following explains how the components are connected together in the code.

* Everything resides in the theme folder (i.e. it's all part of the final WordPress theme which will be shipped).
* The _patterns_ folder contains 2 subfolders:
   * _source_: This is where your actual patterns reside. It is automatically populated with patterns from our [starter kit](https://github.com/moxie-lean/patternlab-starterkit-twig) when you first create your project. After that you can edit them as required and commit the changes to your theme's git repo.
   * _public_: The contents of this folder are generated automatically from your patterns by Pattern Lab (the `generate` command). This forms the Pattern Lab frontend.
* The _src_ folder contains the theme's PHP code. From here you can call the twig templates you created in _patterns/source_ and pass in real data from the WordPress CMS.
* The _vendor/pattern-lab_ folder contains the Pattern Lab code. It's automatically populated by Composer when you set-up the project.

Here's a simplified diagram showing the key folders and files of our theme:

![LEAN Theme Component Structure](http://snaps.getmoxied.net/1y3H1c2k3V2H/Image%202016-08-11%20at%2013.03.52.png)
