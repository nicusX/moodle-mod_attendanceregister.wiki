The module translations are currently available in English and Italian.

However, the module use internal Moodle language support, so you should be able to easily create a translation in any language supported by Moodle.

Please see [Moodle docs](http://docs.moodle.org/dev/String_API#Adding_language_file_to_plugin) for language plugin file format.

You can base your translation on the English language file included in the module.
Every string you can't find in this file is taken from Moodle general strings. You have nothing to do to translate them (they are automatically translated if you install language pack in your site and switch user/site-default language).

Also date/time formatting uses internal Moodle date formatting functions. So you have nothing to do to translate it too.

**If you make a translation of this module in your language, please share it. I'll include it in module distribution**. 
Thanks