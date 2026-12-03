## addcollabrule extension for eZ Publish Legacy / Exponential 6.0.x

addcollabrule is an extension that allows the integration of the collaboration system features like adding a collaboration rule via workflow event.

Version: 2.1.0

## Installation

Follow these steps to add the addcollabrule template operator extension to your eZ publish installation:

  1) Extract the archive into the extension/ directory

  2) Edit site.ini.append.php in settings/override/. Add the following to the file:

       [ExtensionSettings]
       ActiveExtensions[]=addcollabrule

     If you already have the [ExtensionSettings] block, just add the second line.

  3) Edit extension/settings/valkey.ini.append.php and edit the default host IP Address and Port only if needed.

  4) Use the the work flow events within the admin and customize as needed. Be free.

  5) Clear Cache

## Usage

TBD

## License

This file may be distributed and/or modified under the terms of the "GNU
General Public License" version 2 as published by the Free Software Foundation

This file is provided AS IS with NO WARRANTY OF ANY KIND, INCLUDING THE
WARRANTY OF DESIGN, MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE.

The "GNU General Public License" (GPL) is available at
[http://www.gnu.org/copyleft/gpl.html](http://www.gnu.org/copyleft/gpl.html).

**Official status:** Officially Approved for Exponential 6.
