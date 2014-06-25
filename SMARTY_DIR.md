The `SMARTY_DIR` constant is expected to be the full system path to the location of the Brainy class files (`Smarty.class.php`). If you do not set this constant, Brainy will attempt to set it for you.

Setting this constant is usually not necessary. It may, however, be necessary to do so in certain environments with limited privileges or unusual directory structures (i.e.: when Brainy resides outside of your project, or is autoloaded).

This constant expects a trailing slash.