logger service 
![alt text](image-30.png)
In calculator Service
![alt text](image-31.png)

In this the logger service <logMessage> -- is executed so we need to create a spyOn then 
<logMessage()> wont execute 
how ever the constructor of loggerService is executed 
<loggerService = new LogService()> is creating an instance hence the  constructor is getting called 
Angular component Test Bed 

![alt text](image-32.png)
![alt text](image-33.png)
![alt text](image-34.png)
![alt text](image-35.png)
![alt text](image-36.png)
fixture.nativeElement = HTML code 
but in non browser env and for universal browser testing  we must use debug element for native el
![alt text](image-37.png)
![alt text](image-38.png)
we should use query method too to bypass SSR 
![alt text](image-39.png)
fixture.nativeElement == gives /returns the respective components DOM
![alt text](image-40.png)
now inside the whole DOM we need to select the <a> tag only
<NATIVE ELEMENT WORKS IN DOM ONLY >
<IN NON-BROWSER OR SSR MODE THIS FAILS-- HENCE USE DEBUG ELEMENT>
debug elements can understand about the directives <i.e routerLink & custom directives> but native element wont
Also via debug element we can also access the componentInstance which again we can't via 
native element
<fixture.debugElement.componentInstance>
when ever we write <fixture.detectChanges()> ngOnIt() will be automatically called
FOR both parent & child components