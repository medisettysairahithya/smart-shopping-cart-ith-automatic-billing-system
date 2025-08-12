#include <SPI.h>
#include <MFRC522.h>
#include <LiquidCrystal_I2C.h>
#include <Keypad.h>
//#include<SoftwareSerial.h>
LiquidCrystal_I2C lcd(0x27, 16, 2); // Format -> (Address,Width,Height )


//SoftwareSerial mySerial(A4,A5);
const int ROW_NUM    = 4; // four rows
const int COLUMN_NUM = 4; // four columns
char keys[ROW_NUM][COLUMN_NUM] = {
  {'1', '2', '3', 'A'},
  {'4', '5', '6', 'B'},
  {'7', '8', '9', 'C'},
  {'*', '0', '#', 'D'}
};
byte pin_rows[ROW_NUM] = {A3, A2, A1, A0};      // Hint : Pin5 from keypad connect to A0 number pint of arduino
byte pin_column[COLUMN_NUM] = {5, 4, 3, 2}; // hint : Pin1 from keypad connect to 2 number of 
const int add_button =6 ; 
const int remove_button =7;    
const int reset_button = 8;
const int buzzer_Pin = A4; 
#define SS_PIN 10
#define RST_PIN 9
MFRC522 mfrc522(SS_PIN, RST_PIN);   // Create MFRC522 instance.

struct item
{
  String item_name;
  String item_number;
  int item_price;
  int item_quantity;
};

/*struct purchased_item
{
  String item_name;
  String item_price;
};
*/
const int MAX_ITEMS = 6;
const item item_list[MAX_ITEMS]= 
  {
  //Item Name       Item RFID Number   Item Price    Quantity
  {"Tata salt",     "3E 01 36 02",        100},
  {"Milk Powder",   "27 2F C1 01",        50},
  {"Bournvita",     "13 1F A3 0D",        20},
  {"PEN",           "E3 68 DC 12",        10},
  };

String items[MAX_ITEMS];
int quantities[MAX_ITEMS];
int prices[MAX_ITEMS];

int itemCount = 0;  // Keep track of how many items are in the list

int bill_amount = 0;
int remove_buttonState = 0;  
int add_buttonState = 0;  
int reset_buttonState = 0;
int add_item_flag = 1,j=0;
int remove_item_flag = 0;
Keypad keypad = Keypad(makeKeymap(keys), pin_rows, pin_column, ROW_NUM, COLUMN_NUM );
String phone_number;
char key;
int key_Count = 10;
int number_Enter =1,reset_press = 0;
String country_Code = "+91";
String purchased_item;

// Function to add or update an item
void addItem(String itemName, int itemPrice) {
  // Check if the item is already in the list
  for (int i = 0; i < itemCount; i++) {
   //Serial.println(itemCount);
    if (items[i] == itemName) {
      // Item found, update quantity and total price
      quantities[i]++;  // Increase quantity by 1
      prices[i] = itemPrice * quantities[i];  // Update total price
      //Serial.print("Updated: ");
      //Serial.print(itemName);
      //Serial.print(" | Quantity: ");
      //Serial.print(quantities[i]);
      //Serial.print(" | Total Price: ");
      //Serial.println(prices[i]);
      return;  // Exit the function once the item is updated
    }
  }
  
  // If the item wasn't found in the list, add it as a new item
  if (itemCount < MAX_ITEMS) {
     //Serial.println(itemCount);
    items[itemCount] = itemName;  // Add item name to list
    quantities[itemCount] = 1;    // Initial quantity is 1
    prices[itemCount] = itemPrice; // Initial total price is the item's price
    itemCount++;  // Increase the item count
    //Serial.print("Added: ");
    //Serial.print(itemName);
    //Serial.print(" | Quantity: 1");
    //Serial.print(" | Price: ");
    //Serial.println(itemPrice);
  } else {
    // If the list is full, print a message (you can expand this if needed)
    //Serial.println("List is full. Can't add more items.");
  }
}

// Function to remove an item (decrease quantity or remove completely)
void removeItem(String itemName) {
  // Find the item in the list
  for (int i = 0; i < itemCount; i++) {
   //Serial.println(itemCount);
    if (items[i] == itemName) {
      // Item found, check if quantity > 1
      if (quantities[i] > 1) {
        // Decrease quantity by 1 and adjust the price
        quantities[i]--;
        prices[i] = prices[i] - (prices[i] / (quantities[i] + 1));  // Decrease the total price by the price of one item
        //Serial.print("Removed 1 item from: ");
        //Serial.print(itemName);
        //Serial.print(" | Quantity: ");
        //Serial.print(quantities[i]);
        //Serial.print(" | Total Price: ");
        //Serial.println(prices[i]);
      } else {
        // If quantity is 1, remove the item completely from the list
        //Serial.print("Removed: ");
        //Serial.print(itemName);
        //Serial.println(" | Item completely removed.");
        
        // Shift the remaining items to fill the gap
        for (int j = i; j < itemCount - 1; j++) {
          items[j] = items[j + 1];
          quantities[j] = quantities[j + 1];
          prices[j] = prices[j + 1];
        }
        itemCount--; // Decrease item count
      }
      return;  // Exit the function once the item is removed
    }
  }

  // If item not found
  //Serial.println("Item not found in list.");
}

// Function to print the current item list
void printItemList() {
  // //Serial.println(itemCount);
//  //Serial.println("\nCurrent Item List:");
  for (int i = 0; i < itemCount; i++) {
   // mySerial.print(items[i]);
   // mySerial.print(" | Quantity: ");
  //  mySerial.print(quantities[i]);
   // mySerial.print(" | Total Price: ");
    Serial.println(items[i]+"| Quantity: "+quantities[i]+"| Total Price:"+prices[i]);
    delay(1000);
  }
}

void SendMessage()
{
  Serial.println("AT+CMGF=1");    //Sets the GSM Module in Text Mode
  delay(1000);  // Delay of 1000 milli seconds or 1 second
  Serial.println("AT+CMGS=\""+country_Code+phone_number+"\"\r"); // Replace x with mobile number
  
  delay(1000);
   printItemList();
  Serial.println("  Total bill : "+String(bill_amount)+" Rs");// The SMS text you want to send
  delay(1000);
    Serial.println((char)26);// ASCII code of CTRL+Z
  delay(1000);
  //Serial.println("message send");
}
   
void setup() {
  pinMode(remove_button, INPUT);
  pinMode(reset_button, INPUT);
  pinMode(add_button, INPUT);
  //pinMode(buzzer_Pin, OUTPUT);
  Serial.begin(115200);

 // mySerial.begin(9600);
  SPI.begin();      // Initiate  SPI bus

  mfrc522.PCD_Init();   // Initiate MFRC522
  digitalWrite(buzzer_Pin, LOW); 
    lcd.init();
  // Turn on the Backlight
  
  lcd.backlight();
        //Serial.println("Smart Trolley");
  //Serial.println("Billing System");
  lcd.clear(); 
  // Set cursor (Column, Row)
  lcd.setCursor(0, 0);  
  lcd.print("Smart Trolley"); 
  lcd.setCursor(0,1);
  lcd.print("Billing System");
  delay(2000);
  //Serial.println("Smart Trolley");
  //Serial.println("Billing System");
     // Clear the display buffer
  lcd.clear(); 
  // Set cursor (Column, Row)
  lcd.setCursor(0, 0);  
  lcd.print("Please Enter"); 
  lcd.setCursor(0,1);
  lcd.print("Mobile Number");
  delay(1000);
  //Serial.println("Please Enter");
  //Serial.println("Mobile Number");
  delay(1000);
}
void loop()
{
  while(key_Count > 0)
  {
      if(reset_press == 1)
      {
        reset_press = 0;
         lcd.clear(); 
        // Set cursor (Column, Row)
        lcd.setCursor(0, 0);  
        lcd.print("Please Enter"); 
       lcd.setCursor(0,1);
       lcd.print("Mobile Number");
      delay(1000);
      //Serial.println("Please Enter");
      //Serial.println("Mobile Number");
      }
      key = keypad.getKey();
      if (key) 
      {
       phone_number = phone_number + String (key);
       lcd.print(phone_number);
       key_Count--;  
        // Set cursor (Column, Row)
         lcd.clear();
        lcd.setCursor(0, 0);  
        lcd.print("Mobile Number");
        lcd.setCursor(0,1);
        lcd.print(country_Code+phone_number);
        delay(100);
        //Serial.println("Mobile Number");
        //Serial.println(country_Code+phone_number);
         
      }
  }
 if(remove_item_flag == 0)
  {
    lcd.clear(); 
    // Set cursor (Column, Row)
    lcd.setCursor(0, 0);  
    lcd.print("Start purchasing"); 
    lcd.setCursor(0,1);
    lcd.print("your item");
    delay(500); 
  }
  else
  {
    lcd.clear(); 
    lcd.setCursor(0, 0);  
   lcd.print("Start removing"); 
    lcd.setCursor(0,1);
    lcd.print("your item");
    delay(100);     
  }
  //Serial.println("Start purchasing");
  //Serial.println("your item");
   remove_buttonState = digitalRead(remove_button);
  add_buttonState = digitalRead(add_button);
  reset_buttonState = digitalRead(reset_button);
  if(remove_buttonState)
  {
    add_item_flag = 0;
    remove_item_flag = 1;
    lcd.clear(); 
    // Set cursor (Column, Row)
    lcd.setCursor(0, 0);  
    lcd.print("You Can now"); 
    lcd.setCursor(0,1);
    lcd.print("Remove your item");
    delay(500);
    //Serial.println("You Can now");
    //Serial.println("Remove your item");   

  }
  else if(add_buttonState)
  {
    add_item_flag = 1;
    remove_item_flag = 0;
    lcd.clear(); 
    // Set cursor (Column, Row)
    lcd.setCursor(0, 0);  
    lcd.print("You Can now"); 
    lcd.setCursor(0,1);
    lcd.print("add your item");
    delay(1000);
    //Serial.println("You Can now");
    //Serial.println("add your item");  

  }
  else if(reset_buttonState)
  {
        
    lcd.clear();
    lcd.setCursor(0, 0);  
    lcd.print("Item list sent"); 
    lcd.setCursor(0,1);
    lcd.print("on your mobile");
    delay(100);
    //Serial.println("Purchase Item list");
    //Serial.println("sent on your mobile");
    // printItemList();
     //Serial.println("Final Billing Amount : " + String(bill_amount)+" Rs");
   //  delay(1000);
     for(int k = 0 ;k<2;k++)
    {
    SendMessage( );
     }
    delay(1000);
    key_Count = 10;
    phone_number = "";
    reset_press = 1;
    remove_item_flag = 0;
    bill_amount = 0;
    for (int i = 0; i < itemCount; i++) 
    {
    items[i] ="";
    quantities[i]=0;
    prices[i]=0;
    }
    itemCount = 0;
    lcd.clear(); 
    // Set cursor (Column, Row)
    lcd.setCursor(0, 0);  
    lcd.print("Resetting"); 
    lcd.setCursor(0,1);
    lcd.print("Trolley data");
    delay(1000);
    //Serial.println("Resetting");
    //Serial.println("Trolley data")
  }
  
  // Look for new cards
  if ( ! mfrc522.PICC_IsNewCardPresent()) 
  {
    return;
  }
  // Select one of the cards
  if ( ! mfrc522.PICC_ReadCardSerial()) 
  {
    return;
  }
  //Show UID on //Serial monitor
  ////Serial.print("UID tag :");
  String content= "";
  byte letter;
  for (byte i = 0; i < mfrc522.uid.size; i++) 
  {
     ////Serial.print(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " ");
     ////Serial.print(mfrc522.uid.uidByte[i], HEX);
     content.concat(String(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " "));
     content.concat(String(mfrc522.uid.uidByte[i], HEX));
  }
 // //Serial.println();
 // //Serial.println("Message : ");
  content.toUpperCase();
  for(int i = 0 ;i < sizeof(item_list) ; i++)
  {
    if (content.substring(1) == item_list[i].item_number) //change here the UID of the card/cards that you want to give access
    {
      if(add_item_flag == 1)
      {
 
    // purchased_item= purchased_item + item_list[i].item_name+ " :: " + (item_list[i].item_quantity)  + " :: " + (item_list[i].item_price * item_list[i].item_quantity) + "Rs";
     //purchased_item= purchased_item + " :: " + item_list[i].item_price + "Rs";
    // purchased_item= purchased_item + "\n" ;
          addItem(item_list[i].item_name,item_list[i].item_price);
          bill_amount = bill_amount + item_list[i].item_price;
  //      //Serial.println("you have purchased = " + item_list[i].item_name);
  //      //Serial.print("Purchased item price");
  //      //Serial.println(item_list[i].item_price);
  //      //Serial.print("Total billing amount");
  //      //Serial.println(bill_amount);
  //      delay(1000);
          digitalWrite(buzzer_Pin, HIGH);
          delay(1000);
          digitalWrite(buzzer_Pin, LOW); 
          lcd.clear(); 
          // Set cursor (Column, Row)
          lcd.setCursor(0, 0);  
          lcd.print(item_list[i].item_name ); 
          lcd.setCursor(0,1);
          lcd.print(String(item_list[i].item_price)+" Rs");
          delay(2000);
          //Serial.println(item_list[i].item_name ); 
          //Serial.println(String(item_list[i].item_price)+" Rs");
      }
      else if(remove_item_flag == 1)
      {
        if(bill_amount > 0)
        {
          bill_amount = bill_amount - item_list[i].item_price;
           removeItem(item_list[i].item_name);
  //      //Serial.println("you have purchased = " + item_list[i].item_name);
  //      //Serial.print("Purchased item price");
  //      //Serial.println(item_list[i].item_price);
  //      //Serial.print("Total billing amount");
  //      //Serial.println(bill_amount);
  //      delay(1000);
          digitalWrite(buzzer_Pin, HIGH);
          delay(500);
          digitalWrite(buzzer_Pin, LOW);  
          lcd.clear(); 
          // Set cursor (Column, Row)
          lcd.setCursor(0, 0);  
          lcd.print(item_list[i].item_name ); 
          lcd.setCursor(0,1);
          lcd.print("removed");
          delay(1000); 
          //Serial.println(item_list[i].item_name );  
          //Serial.println("removed");

          
        }
        else
        {
          lcd.clear(); 
          // Set cursor (Column, Row)
          lcd.setCursor(0, 0);  
          lcd.print("Your trolley is" ); 
          lcd.setCursor(0,1);
          lcd.print("empty now");
          delay(500);
          //Serial.println("Your trolley is" );  
          //Serial.println("empty now");
    
        }
      }
    }
  }
  lcd.clear(); 
  // Set cursor (Column, Row)
  lcd.setCursor(0, 0);  
  lcd.print("Total Billing"); 
  lcd.setCursor(0,1);
  lcd.print(String(bill_amount)+" Rs");
  delay(1000);
  //Serial.println("Total Billing");  
  //Serial.println(String(bill_amount)+" Rs");


}
