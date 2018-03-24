# AutoStripAttributes Custom Filter Recipes

The gem is kept small and simple by choice. See the manual at https://github.com/holli/auto_strip_attributes/ .

This page includes some custom filters that were not included in the gem as options but might otherwise be helpful. See https://github.com/holli/auto_strip_attributes#custom-filters for more info.

### Titleize

```
AutoStripAttributes::Config.setup do
  set_filter :titleize => false do |value|
    !value.blank? && value.respond_to?(:titleize) ? value.titleize : value
  end
end

```