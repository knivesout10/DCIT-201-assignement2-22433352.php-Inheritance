HOUNAKEY Ebenezer-22433352 



# Campus Shop Products

## How to run

    php index.php

## Why SmartPhone can use $this->name but not $this->sku

`$name` is `protected`, so it can be used in Product and in every class that
inherits from it, including SmartPhone (through ElectronicItem).

`$sku` is `private`, so it can be used only by code written inside Product.
SmartPhone objects still store a SKU, but SmartPhone reads it through
`getSku()`.

## Trying to override getSku() in FoodItem

I added this method to FoodItem:

    public function getSku(): string
    {
        return 'FOOD';
    }

PHP reported:

    Fatal error: Cannot override final method Product::getSku() in FoodItem.php on line 27

`getSku()` is declared `final` in Product, so no subclass may override it. This
makes sure every product returns its real stock code. I removed the method
after testing.



AI toools was used to understand each concepts and verify if each question was answered accurately






https://github.com/knivesout10/DCIT-201-assignement2-22433352.php-Inheritance/blob/main/Question2/Smartphone.php