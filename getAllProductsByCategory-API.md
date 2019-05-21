## **URL**

http://localhost:3000/getAllProductsByCategory

## **HEADER**

Content-Type application/json

## **METHOD**

GET

## **REQUEST PAYLOAD**
{
	"Category": "Fruit"
}

## **SUCCESS RESPONSE**

[
    {
        "_id": "5ce38063f79f5d2dec85dfc2",
        "Id": "p1",
        "Title": "Banana",
        "Category": "Fruit",
        "SubCategory": "Musaceae",
        "Manufacturer": "The banana company",
        "Contents": "Banana",
        "Description": "The banana is an edible fruit, botanically a berry, produced by several kinds of large herbaceous flowering plants in the genus Musa. In some countries, bananas used for cooking may be called plantains. The fruit is variable in size, color and firmness, but is usually elongated and curved, with soft flesh rich in starch covered with a rind which may be green, yellow, red, purple, or brown when ripe. The fruits grow in clusters hanging from the top of the plant. Almost all modern edible parthenocarpic (seedless) bananas come from two wild species - Musa acuminata and Musa balbisiana. The scientific names of most cultivated bananas are Musa acuminata, Musa balbisiana, and Musa x paradisiaca for the hybrid Musa acuminata x M. balbisiana, depending on their genomic constitution. The old scientific name Musa sapientum is no longer used. It is also yellow.",
        "Organic": "true",
        "ImageUrl": "http://www.loop54.com/hubfs/demo_images/banana.jpg",
        "OrgPrice": 7,
        "Price": 7,
        "Created_date": "2019-05-21T04:36:51.574Z",
        "__v": 0
    },
    {
        "_id": "5ce38582172408654453886e",
        "Id": "p3",
        "Title": "Apple",
        "Category": "Fruit",
        "SubCategory": "Rosaceae",
        "Manufacturer": "Fruits n Veggies",
        "Contents": "Apple",
        "Description": "The apple tree (Malus domestica) is a deciduous tree in the rose family best known for its sweet, pomaceous fruit, the apple. It is cultivated worldwide as a fruit tree, and is the most widely grown species in the genus Malus. The tree originated in Central Asia, where its wild ancestor, Malus sieversii, is still found today. Apples have been grown for thousands of years in Asia and Europe, and were brought to North America by European colonists. Apples have religious and mythological significance in many cultures, including Norse, Greek and European Christian traditions.",
        "Organic": "false",
        "ImageUrl": "http://www.loop54.com/hubfs/demo_images/apple.jpg",
        "OrgPrice": 6,
        "Price": 6,
        "Created_date": "2019-05-21T04:58:42.060Z",
        "__v": 0
    },
    {
        "_id": "5ce385a31724086544538872",
        "Id": "p7",
        "Title": "Organic Apple",
        "Category": "Fruit",
        "SubCategory": "Rosaceae",
        "Manufacturer": "The banana company",
        "Contents": "Apple",
        "Description": "The apple tree (Malus domestica) is a deciduous tree in the rose family best known for its sweet, pomaceous fruit, the apple. It is cultivated worldwide as a fruit tree, and is the most widely grown species in the genus Malus. The tree originated in Central Asia, where its wild ancestor, Malus sieversii, is still found today. Apples have been grown for thousands of years in Asia and Europe, and were brought to North America by European colonists. Apples have religious and mythological significance in many cultures, including Norse, Greek and European Christian traditions.",
        "Organic": "true",
        "ImageUrl": "http://www.loop54.com/hubfs/demo_images/greenapple.jpg",
        "OrgPrice": 7,
        "Price": 7,
        "Created_date": "2019-05-21T04:59:15.180Z",
        "__v": 0
    },
    {
        "_id": "5ce385f0172408654453887c",
        "Id": "p17",
        "Title": "Orange",
        "Category": "Fruit",
        "SubCategory": "Citrus",
        "Manufacturer": "Fruits n Veggies",
        "Contents": "Orange",
        "Description": "The orange (specifically, the sweet orange) is the fruit of the citrus species Citrus x sinensis in the family Rutaceae.",
        "Organic": "false",
        "ImageUrl": "http://www.loop54.com/hubfs/demo_images/orange.jpg",
        "OrgPrice": 5,
        "Price": 5,
        "Created_date": "2019-05-21T05:00:32.191Z",
        "__v": 0
    }
]

## **RESPONSE (NO RECORDS FOUND)**
{
    "status": "SUCCESS",
    "message": "No Records Found"
}