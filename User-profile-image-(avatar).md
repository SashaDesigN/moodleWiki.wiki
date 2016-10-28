# User profile image (avatar)

To get user profile image you need to use this code:

```php
// get row
$user = $DB->get_record( 'user', array('username'=>'username') );

if( $user->picture ){
   $user_priofile_pic = $DB->get_record("files", array("id" => $user->picture ));
   $imagepath = $user_priofile_pic->contextid."/user/".$user_priofile_pic->filearea."/".$user_priofile_pic->filename;
   $image = $CFG->wwwroot."/pluginfile.php/".$imagepath;
} else {
    // default profile image
    $image = $CFG->wwwroot."/user/pix.php/0/f1.jpg";
}
```
