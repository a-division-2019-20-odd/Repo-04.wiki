void setup() {
  // put your setup code here, to run onc
Serial.begin(9600);     
pinMode(1,OUTPUT);    
pinMode(2,OUTPUT);    
pinMode(3,OUTPUT);   
pinMode(4,OUTPUT);    
pinMode(5,OUTPUT);     
pinMode(6,OUTPUT);    
pinMode(7,OUTPUT);    
pinMode(8,OUTPUT);  
pinMode(9,OUTPUT);   
pinMode(10,OUTPUT);     
pinMode(11,OUTPUT);     
pinMode(12,OUTPUT);     

}

void loop() { .     
  // put your main code here, to run repeatedly:     
  if (Serial.read()==1) .  
  {   digitalWrite(1,HIGH);      
      digitalWrite(2,LOW);     
      Serial.println("1");     
  }
 if (Serial.read()==2) .     
 { digitalWrite(3,HIGH);     
   digitalWrite(4,LOW);     
   digitalWrite(5,HIGH);      
   digitalWrite(6,LOW);       
    Serial.println("2");        
 } .     
 if (Serial.read()==3) .    
 { digitalWrite(7,HIGH);     
   digitalWrite(8,LOW);    
   digitalWrite(9,HIGH);      
   digitalWrite(10,LOW);         
    Serial.println("3");      
 }
 if (Serial.read()==4) .    
 { digitalWrite(11,HIGH);          
   digitalWrite(12,LOW);      
    Serial.println("4");        
 } .    
} .      