### **Plugin Activation**

Ensure the seamless installation and activation of the Block Catalog plugin.

### **Test Steps**

* Install the Block Catalog plugin from the WordPress repository.
* Activate the plugin.
* Verify that there are no activation errors or conflicts with other plugins

### **Expected Result:**

No activation errors or conflicts with other plugins should be displayed.

---
### **Block Catalog**

Ensure that the blocks catalog option is visible in 'Tools' and you can index post type.

### **Test Steps**

* Go to the Tools -> Block Catalog
* Select Post Type(s)
* Click on Index

### **Expected Result:**

* Selected post type should be indexed.
* 'View Block Catalog' link should be appeared with the number of post indexed on Success message banner.

---
### **Block Catalog List**

Ensure that block catalog list should be appeared when you index the posts.

### **Test Steps**

* Go to the Tools -> Block Catalog
* Select Post Type(s)
* Click on Index
* Go to Posts -> Block Catalog

### **Expected Result:**

* Ensure that indexed posts' blocks are listed in the block catalog.
* Make sure the block name, block slug, and count appeared correctly on the block catalog listing.

---
### **Add New Block Catalog**
Ensure that you can add new block catalog.

### **Test Steps**
* Go to Posts -> Block Catalog
* Add Name, Slug, Parent Category
* Click on "Add New Block Catalog"

### **Expected Result:**
Block catalog should be added in the list.

---
### **Delete index**

Make sure indexed post type should be delete when you click on 'Delete Index' Button.

### **Test Steps**

* Go to the Tools -> Block Catalog
* Select Post Type(s)
* Click on Index
* Click on Delete Index button

### **Expected Result:**

* Indexed post type should be deleted.
* Make sure there is no block catalog available in block catalog list.