## **URL**

http://localhost:3000/addCategory

## **HEADER**

Content-Type application/json

## **METHOD**

POST

## **REQUEST PAYLOAD**

{
      "title": "Fruit",
      "id": "c1",
      "description": "Fruits are the means by which angiosperms disseminate seeds. ... In common language usage, fruit normally means the fleshy seed-associated structures of a plant that are sweet or sour, and edible in the raw state, such as apples, bananas, grapes, lemons, oranges, and strawberries.",
      "child_categories": [
        {
          "title": "Musaceae",
          "id": "cc1",
          "description": "Musaceae is a family of flowering plants composed of three genera with ca 91 known species, placed in the order Zingiberales. The family is native to the tropics of Africa and Asia."
        },
        {
          "title": "Rosaceae",
          "id": "cc2",
          "description": "Rosaceae, the rose family, is a medium-sized family of flowering plants, including 4,828 known species in 91 genera. The name is derived from the type genus Rosa."
        },
        {
          "title": "Citrus",
          "id": "cc3",
          "description": "Citrus is a genus of flowering trees and shrubs in the rue family, Rutaceae. Plants in the genus produce citrus fruits, including important crops such as oranges, lemons, grapefruits, pomelos, and limes."
        }
      ]
   }


## **RESPONSE**

{
    "status": "SUCCESS",
    "message": "One Category added successfully"
}

## **VALIDATION ERROR RESPONSE**
{
    "errors": {
        "title": {
            "message": "Kindly enter the title of the category",
            "name": "ValidatorError",
            "properties": {
                "message": "Kindly enter the title of the category",
                "type": "required",
                "path": "title",
                "value": ""
            },
            "kind": "required",
            "path": "title",
            "value": ""
        }
    },
    "_message": "Categories validation failed",
    "message": "Categories validation failed: title: Kindly enter the title of the category",
    "name": "ValidationError"
}