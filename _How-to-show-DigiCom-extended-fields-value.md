# How to show DigiCom extended fields value
This topic is to cover how to show the extended fields value that you have created through template override. if you didn't cover that topic please do that first and then follow this guide.

[How to extend DigiCom from core](https://github.com/themexpert/digicom/wiki/_How-to-extend-DigiCom-from-core)

As you already know how these two:
1. How to create DigiCom Templates override
2. How to extend DigiCom from core

**Now i'll show you how to show those value in your view file**

You can show those value in these files `product.php` and `category_item.php` file. there maybe other view like order page or cart page you can show them too, but now i'll only show you for these pages.

So lets open any of these files `product.php` or `category_item.php` with your favorite editor and write
these code:
```sh
$attribs = json_decode($this->item->attribs);
```

and you have all of your info there in `$attribs` variable.
lets show a value from this object variable.
```sh
<?php echo $attribs->sample; ?>

//output will be
Its test value
```

so based on your xml field name, you can get all value and show them as you wish.

thanks