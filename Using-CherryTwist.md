### Recording Audio
```java
//Audio.record(recording time(ms), file path);
Audio.record(5000, "src/myaudio");
```
This records audio for a certain amount of time and saves it to the specified file path.

### Using and Creating Vectors
CherryTwist has vector2, vector3 and vector4. here's how you can use them.
```java
Vector2 myVector2 = new Vector2(1, 2);
Vector3 myVector3 = new Vector3(1, 2, 3);
Vector4 myVector4 = new Vector4(1, 2, 3, 4);

//printing the values of a vector
System.out.println(myVector2);
System.out.println(myVector3);
System.out.println(myVector4);

//adding vectors
Vector.add(myVector2, myVector2);
Vector.add(myVector3, myVector3);
Vector.add(myVector4, myVector4);

//subtracting vectors
Vector.subtract(myVector2, myVector2);
Vector.subtract(myVector3, myVector3);
Vector.subtract(myVector4, myVector4);

//multiplying vectors
Vector.multiply(myVector2, myVector2);
Vector.multiply(myVector3, myVector3);
Vector.multiply(myVector4, myVector4);

//dividing vectors
Vector.divide(myVector2, myVector2);
Vector.divide(myVector3, myVector3);
Vector.divide(myVector4, myVector4);
```