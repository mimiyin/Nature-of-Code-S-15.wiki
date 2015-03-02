## Preview
   * Videos + Book Chapters, Examples for Week 5
      * For each of the examples, what can the autonomous agent perceive?
      * For each of the examples, how does the agent react to its environment? What are its priorities?

### Systems! Add it to a previous assignment or make a new one.  Some suggestions:

* Use a particle system in the design of a "Mover" object.  In other words take, say, one of our earlier examples and instead of rendering a Mover object as a simple circle, emit particles from the mover's location.  For example, building off [Chapter 3’s "Asteroids" example](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/Processing/chp3_oscillation/Exercise_3_05_asteroids), use a particle system to emit particles from the ship’s “thrusters” whenever a thrust force is applied. The particles’ initial velocity should be related to the ship’s current direction. ([Sample Answer](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp4_systems/Exercise_4_04_asteroids))
* Create a particle system where the particles respond to each other via forces.  For example, what if you connect the particles with spring forces?  Or an attraction / repulsion force? ([Sample Answer 1](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp4_systems/Exercise_4_10_particleintersection), [Sample Answer 2](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp4_systems/Exercise_4_10_particlerepel))
* Model a specific visual effect using a particle system -- fire, smoke, explosion, waterfall, etc.
* Create a simulation of an object shattering into many pieces. How can you turn one large shape into many small particles? What if there are several large shapes on the screen and they shatter when you click on them? ([Sample Answer](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp4_systems/Exercise_4_06_Shatter))
* Create a particle system with different “kinds” of particles in the same system. Try varying more than just the look of the particles. How do you deal with different behaviors using inheritance?
* Use an array of images and assign each Particle object a different image. Even though single images are drawn by multiple particles, make sure you don’t call loadImage() any more than you need to, i.e. once for each image file. ([Sample Answer](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp4_systems/Exercise_4_12_ArrayofImages))

Please create a web page to document your homework. Make sure it include some visual documentation of your work as well as the source code.  To the extent possible, please post your link before 10am on Monday morning, Mar 2.  I will go through them and select ~5 assignments to look at in class.  

### Add questions about Chapter 5: Autonomous Agents: 
   * [Examples of Questions](https://github.com/ITPNYU/ICM-2014/wiki/Examples-Questions)
   * <b>Edson</b> Does it make sense to use subclasses when you have a particle object that can be used with different images? Does this slow down performance? Or should we just a for loop in the main sketch.
 * <b>Edson</b> It's a more a comment than a question. As we start to work with subclasses and polymorphism I get easily lost with the parameters that we have to pass in the constructors. I feel like everything that you have to pass between become lost in a maze. I can't connect the dots. Is there anyway to make this flow easier to see?

### Post your work
   * AV Sehyun Kim [Particle System](http://kimsehyun.kr/#NOC_W04)
   * Chrisanthy Surya [Dali Shatter Effect](http://alilsegue.net/2015/03/01/dali-shatter-effect/), [code](https://www.dropbox.com/sh/z2c4o62sm54rd94/AACW_3cY2dRlfhOQXj0RofDDa?dl=0)
   * Gabriel [confetti ball] (http://www.gandradep.com/?p=344)
   * Joseph Mango [Core] (http://jmangoitp.com/core-spin/)
   * Sergio [Roots] (http://itp.smorad.com/2015/03/particle-systems/)
   * Sehwan [Cell] (http://thinkingclay.com/index.php/week4_-cell/)
   * Oryan
   * [Song] (http://www.songhitp.com/?p=531)
   * Brett Stiller
   * Nick
   * CiCi [Drawio](http://104.131.170.245:3000/drawio/view/)
   * Stream
   * Edson [Dolphins] (https://medium.com/@edsonsoares/particle-systems-cace9673740a)
   * Craig -- [Seiffert's Spherical Spiral] (http://www.craigwentdigital.com/2015/03/nature-of-code-week-5-particle-systems/)
   * [Joanna](http://www.iamjoanna.com/blog/?p=326)
   * Tigran
   * Karthik [Fireworks](http://www.karthikpatanjali.com/Blogs/week-4-fireworks/)