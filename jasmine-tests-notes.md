describe('test-name/test-desc',function(){
    it('title of test',function(){

    })
})
expectations are always true/false 

toThrow() / toThrowError() -- expect a function to throw error

expect(calculator.divide(0)).toThrow() -- this is wrong 
expect(function(){calculator.divide(0)}).toThrow() -- this is correct

toMatch()
expect(<string>).toMatch(<regex>)
CUSTOM MATCHER  --- 
![alt text](image-1.png) -- registering the custom matcher 
![alt text](image.png)
we write the test specs by Using <JASMINE SYNTAX>
<KARMA> -- tool that runs/execute these specs
        -- contains path of source and test files
        -- browser independent 
        
in jasmine while using <arrow function> and using <this> keyword the context value changes 
eg: wrong , wont work 
![alt text](image-2.png)
so we have to re write as 
![alt text](image-3.png)

callFake
![alt text](image-4.png)


![alt text](image-9.png)

returnValue -- just return a value and bypass all logic
![alt text](image-5.png)

returnValues() -- multiple return values 
![alt text](image-6.png)

throwError() test :
wrong implementation 
![alt text](image-7.png)
right implementation
![alt text](image-8.png)

<spyOn> does not work with getter and setter methods.
using <Object.defineProperty()> -- make a getter property


![alt text](image-10.png)
takes 3 arguments -- 1>Object name ,2> desc  3> the value to return
configurable : true -- we can do anything on this , change name , delete 
enumerable -- property visible along with object --- 
![alt text](image-11.png)
spyOn getter properties 
![alt text](image-12.png)

![alt text](image-14.png)

![alt text](image-13.png)

see video 54 to get exact spyon Getters 
[text](https://www.youtube.com/watch?v=JD3dsbypAY4&list=PL_euSNU_eLbcpJdoM-WWzUlNNVM4TwtMl&index=54)

async functions using promise 
![alt text](image-15.png) -- this makes actual api call 
so we need to mock the api call 
![alt text](image-16.png)
![alt text](image-17.png)
is spy on function is promise 
![alt text](image-18.png)

async and await 
![alt text](image-19.png)
but donot use done call back too
![alt text](image-20.png)


----VIDEO 62,63,64----
KARMA CONFIGURATION 
![alt text](image-21.png)
FINAL CONFIGURATION WITH COVERAGE AND BROWSER SUPPORT 
![alt text](image-22.png)


ANGULAR TESTING ---------------------------------------------->>>>
2 services - <Calculator Service>  depends on <Logger Service>
then  in <Calculator Service>
![alt text](image-23.png)
![alt text](image-24.png)
as per this it will automatically call the logger service function 
but we don't want to call during testing
Hence we will mock this using <JASMINE SPIES>
![alt text](image-26.png)
but the logger service constructor will be called 
![alt text](image-25.png)
this called due to instantiation of the logger service 
hence we will spu using jasmine.CreateSpyObject('<Service Name>',['<method name>'])
![alt text](image-27.png)
Now using <beforeEach>
![alt text](image-28.png)

As delete service is an observable so we return the values as 
<returnValues(of(true))>
![alt text](image-29.png)
