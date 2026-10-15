# Analog Clock Widget for GetSimple CE

A fixed-position analog clock widget for GetSimple CE with customizable settings.

---

## Features

* **Fixed Positioning:** Easily place the clock on the screen with flexible layout options including Top, Bottom, Left, Right, or Center.
* **Fully Customizable Styling:** Adjust the widget opacity, overall clock size, numbers font size, and the lengths for the hour, minute, and second hands.
* **Color Customization:** Personalize the colors for the background, numbers, hour hand, minute hand, and second hand.
* **Backend Settings Panel:** Convenient admin settings tab in your GetSimple dashboard to configure and save your preferences.

---

## Installation & Usage

1. Place the plugin file into your GetSimple `plugins` directory.
2. Activate the plugin from your GetSimple administration panel.
3. Go to the **Clock Settings** tab under the backend menu to customize your clock preferences.
4. Add the following template tag into your theme's body section:

```php
<?php get_gs_clock(); ?>
