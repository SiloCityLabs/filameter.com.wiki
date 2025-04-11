📌 Guide to Creating Your Own QR Code Labels
--------------------------------------------

We use a custom short url redirector to make a lightweight, QR redirector designed for labeling and organizing your 3D printing filament spools.

### 🔗 Step 1: Create a Custom Redirect

Use the format:

```
https://3dp.yt/custom/{id}
```

*   {id} should be **random** (e.g. a7f92b) or **incrementing** (e.g. 00123) for simplicity and uniqueness.
    
*   Avoid using descriptive names. Instead, keep IDs short and system-generated to prevent collisions or name conflicts.
    

### 🖨️ Step 2: Print the QR Code Label

With a label maker like the **Niimbot** (or any thermal printer that supports QR codes):

1.  `https://3dp.yt/custom/00457`
    
2.  Add the {id} as plain text beneath or beside the QR for manual entry if scanning fails.
    
3.  Print and stick it on your container, part, or equipment.
    

### ✅ Best Practices

*   Use an ID generator or auto-increment system for consistency.
    
*   Save the mapping between each {id} and its target URL in a spreadsheet or database.
    
*   Include a human-readable copy of the ID on the label in case QR scanning is unavailable.
___

Fork or contribute:**🔗** [**github.com/SiloCityLabs/3dp.yt**](https://github.com/SiloCityLabs/3dp.yt)