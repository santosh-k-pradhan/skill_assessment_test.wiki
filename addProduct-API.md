## **URL**

http://localhost:3000/addProduct

## **HEADER**

Content-Type application/json

## **METHOD**

POST

## **REQUEST PAYLOAD**

{
  "Id": "p2",
  "Title": "Cinnamon roll",
  "Category": "Bakery",
  "SubCategory": "Cookies and sweets",
  "Manufacturer": "Awesome bakery",
  "Contents": "Wheat flour,Cinnamon,Bunnies",
  "Description": "A cinnamon roll (also cinnamon bun, cinnamon swirl, cinnamon Danish and cinnamon snail) is a sweet roll served commonly in Northern Europe and North America. In North America its common use is for breakfast. Its main ingredients are flour, cinnamon, sugar, and butter, which provide a robust and sweet flavor. In some places it is eaten as a breakfast food and is often served with cream cheese or icing.",
  "Organic": false,
  "ImageUrl": "http://www.loop54.com/hubfs/demo_images/cinnamonroll.jpg",
  "OrgPrice": 5,
  "Price": 5
}


## **RESPONSE**

{
    "status": "SUCCESS",
    "message": "One product added successfully"
}

## **VALIDATION ERROR RESPONSE**
{
    "errors": {
        "Id": {
            "message": "Kindly enter the id of the product",
            "name": "ValidatorError",
            "properties": {
                "message": "Kindly enter the id of the product",
                "type": "required",
                "path": "Id",
                "value": ""
            },
            "kind": "required",
            "path": "Id",
            "value": ""
        }
    },
    "_message": "Products validation failed",
    "message": "Products validation failed: Id: Kindly enter the id of the product",
    "name": "ValidationError"
}