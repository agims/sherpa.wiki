# Sass Files

## File Structure
We have the Sass files (in scss format) in the scss/ folder.  They are organized in a (hopefully) logical way.  Here's the structure:

* bootstrap/
   * mixins/
      * _alerts.scss
      * _background-variant.scss
      * _border-radius.scss
      * _buttons.scss
      * _center-block.scss
      * _clearfix.scss
      * _forms.scss
      * _gradients.scss
      * _grid-framework.scss
      * _grid.scss
      * _hide-text.scss
      * _image.scss
      * _labels.scss
      * _list-group.scss
      * _nav-divider.scss
      * _nav-vertical-align.scss
      * _opacity.scss
      * _pagination.scss
      * _panels.scss
      * _progress-bar.scss
      * _reset-filter.scss
      * _resize.scss
      * _responsive-utility.scss
      * _size.scss
      * _tab-focus.scss
      * _table-row.scss
      * _text-emphasis.scss
      * _text-overflow.scss
      * _vendor-prefixes.scss
   * _alerts.scss
   * _badges.scss
   * _breadcrumbs.scss
   * _button-groups.scss
   * _buttons.scss
   * _carousel.scss
   * _close.scss
   * _code.scss
   * _component-animations.scss
   * _dropdowns.scss
   * _forms.scss
   * _glyphicons.scss
   * _grid.scss
   * _input-groups.scss
   * _jumbotron.scss
   * _labels.scss
   * _list-group.scss
   * _media.scss
   * _mixins.scss
   * _modals.scss
   * _navbar.scss
   * _navs.scss
   * _normalize.scss
   * _pager.scss
   * _pagination.scss
   * _panels.scss
   * _popovers.scss
   * _print.scss
   * _progress-bars.scss
   * _responsive-embed.scss
   * _responsive-utilities.scss
   * _scaffolding.scss
   * _tables.scss
   * _theme.scss
   * _thumbnails.scss
   * _tooltip.scss
   * _type.scss
   * _utilities.scss
   * _variables.scss
   * _wells.scss
* _bootstrap-compass.scss
* _bootstrap-variables.sass (in SASS format)
* _bootstrap.scss
* _non-responsive.scss
* _sherpa-buttons.scss
* _sherpa-footer.scss
* _sherpa-general.scss
* _sherpa-header.scss
* _sherpa-home.scss
* _sherpa-main.scss
* _sherpa-navbar.scss
* _sherpa-sidebar.scss
* _sherpa-variables.scss
* _wp-core.scss
* style.scss

## How They're Used
The file that controls everything is `style.scss` which is compiled into `style.css`.

The way it's initially set up is to be a responsive site.  If you are making a non-responsive site, go into `style.scss` and uncomment the line for importing `non-responsive`.