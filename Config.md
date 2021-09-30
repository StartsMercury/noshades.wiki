# Main Category

 - `boolean` **Enabled** - `true` uses installed features; otherwise use Minecraft's default.
 - `boolean` **Reload Chunks** - `true` reloads rendered chunks to apply changes; otherwise don't rerender and changes are not applied.
 - `float` **Default Lightness** - the base default [lightness](https://github.com/StartsMercury/noshades/wiki#-lightness).

# Lightness Categories

This is the common structure for the _Block Lightness Category_, and _Fluid Lightness Category_.

 - `boolean` **Seperate** - `true` uses this category's config seperately defined from the [Main Category](https://github.com/StartsMercury/noshades/wiki/_new#main-category-structure). **`upcoming 4.0.0`**
 - `boolean` **Default Seperate** - `true` uses this category's _default lightness_; otherwise use [Main Category](https://github.com/StartsMercury/noshades/wiki/_new#main-category-structure)'s default.
 - `float` **Default Lightness** - this category's default [lightness](https://github.com/StartsMercury/noshades/wiki#-lightness).
 - `Map<String, Float>` **Mappings** - maps registered identifiers to their individual [lightness](https://github.com/StartsMercury/noshades/wiki#-lightness) value; uses _default lightness_ as default.

 - **Block Lightness Category** - is for block lightness config.
 - **Fluid Lightness Category** - is for fluid lightness config.