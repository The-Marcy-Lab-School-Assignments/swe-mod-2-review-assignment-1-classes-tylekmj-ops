# Short Response

## Question 1

For each scenario, identify whether the relationship is **inheritance** or **composition**, and provide a brief explanation.

For example, a `Song` and a `MediaItem` have an inheritance relationship because "a song is a type of media item". Meanwhile a team and player have a composition relationship because "a team has many players".

1. A `Car` class and an `Engine` class, where a car contains an engine
2. A `Dog` class and an `Animal` class, where a dog is a type of animal
3. A `Classroom` class and a `Student` class, where a classroom contains multiple students
4. A `Rectangle` class and a `Shape` class, where a rectangle is a type of shape
5. A `Computer` class and a `CPU` class, where a computer contains a CPU
6. A `Manager` class and an `Employee` class, where a manager is a type of employee

### Response 1

1. Composition - All cars have engines
2. Inheritance - A dog is a type of animal
3. Composition - Classrooms have students
4. Inheritance - A rectangle is a shape
5. Composition - All computers have a CPU
6. Inheritance - A manager is just an employee with a higher status

---

## Question 2

In Problem 1, you are asked to implement a `Song`, `Podcast`, and `Audiobook` classes that all extend the `MediaItem` base class. Each class has their own `play()` method. This demonstrates **polymorphism**.

In your own words, explain what polymorphism means and why it is useful. Use the `MediaItem` example from this assignment to support your explanation.

### Response 2

Polymorphism is when multiple objects have the same functionality even if they're implemented differently. It's useful because it can stop a programmer from writing out the same code. 

For example.

```js
class MediaItem {
  constructor(title, duration) {
    (this.title = title), (this.duration = duration);
  }

  play() {
    return `Playing: ${this.title}`;
  }

  getFormattedDuration() {
    let minute = Math.floor(this.duration / 60);
    let second = this.duration - minute * 60;
    second = second < 10 ? `0${second}` : second;

    return `${minute}:${second}`;
  }
}

class Song extends MediaItem {
    constructor(title, duration, artist) {
        super(title, duration)
        this.artist = artist
    }

    play() {
        return `Playing: ${this.title} by ${this.artist}`
    }
}

const mySong = new Song("Bohemian Rhapsody", 354, "Queen")
console.log(mySong.getFormattedDuration())
```

The song class is able to use the method getFormattedDuration() from MediaItem. This is an example of polymorphism because 2 different objects(MediaItem and Song) are able to have the same functionality and this saves programmers from having to write things like getFormattedDuration() multiple times across all classes.


---

## Question 3

In JavaScript classes, properties and methods can be either **instance-level** or **static**.

a) What is the difference between an instance property and a static property?

b) Give an example of when you would want to use a static property or method instead of an instance property or method.

### Response 3

a) The difference between an instance property and a static property is that when it comes to a static property, it'll be the same value throughout all object instances. Instance properties have different values depending on what's being done inside the instance. 

b) Normally a programmer would want to use a static property over an instance property when you want a universal property or method. For example, say you created school class, each subject has its own property. You'd want a static method to show exactly how many classes a school has since the number of classes isn't something that varies from instance to instance