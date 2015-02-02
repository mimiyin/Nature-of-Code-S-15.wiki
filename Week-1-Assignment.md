## Review + Preview
   * Videos + Book Chapters, Examples for Week 1
      * Brain teaser for Week 1: Can you think of 3 different ways to use noise() or randomGaussian() to affect the movement of the Random Walker?
   * Videos + Book Chapters, Examples for Week 2
      * Brain teaser for Week 2: Take one of the <b>motion101_acceleration</b> examples in the chp1_vectors, can you draw a vector diagram that represents all of the vector math that’s happening in 1 frame of animation ?


## Ideas / Suggestions
1. Develop a program that experiments with motion.
   * Create a random walker with dynamic probabilities.  For example, can you give it a 50% chance of moving in the direction of the mouse?
   * Gaussian random walk is defined as one in which the step size (how far the object moves in a given direction) is generated with a normal distribution.  Implement this variation of our random walk.
   * Try implementing a [self-avoiding walk](http://en.wikipedia.org/wiki/Self-avoiding_walk).
   * Try implement the random walk known as [a Levy Flight](http://en.wikipedia.org/wiki/L%C3%A9vy_flight).
   * Try a walk in 3D, for example: [http://en.wikipedia.org/wiki/Quantum_Cloud](http://en.wikipedia.org/wiki/Quantum_Cloud).
   * Rewrite your Walker class with PVectors. Make a bunch of them Can your walkers display a normal distribution of walking pace?
   * Use the random walker as a template to simulate some real-world "natural" motion. Can you develop a set of rules for simulating that behavior?  Ideas: nervous fly, hopping bunny, slithering snake, etc.  Consider the challenge of using minimal visual design, i.e. black and white primitive shapes.  Can you give your "being" a personality?  Can it express emotions -- happiness, sadness, fear?  

2. Apply the rules of motion to another medium of expression: sound, color, number, scale...
   * Walk through RGB or HSB space (as opposed to XYZ)
   * Walk through Pan, Amplitude, Pitch (as opposed to XYZ)
   * Plot an "orchestra" of instruments on an XY plane and move a melody through it like: [Rite of Spring](https://www.youtube.com/watch?v=lWotpIy0uTg) or [Bolero](https://www.youtube.com/watch?v=KK23BhEQVyU)
   * Create a constantly morphing creature shape using createShape() or curve() or bezier(). Play with how you change the number of vertices, anchor points. Make use of vector math to change the length and angle of the segments of the shape.

3. There are also more exercises in [The Nature of Code Introduction](http://natureofcode.com/book/introduction/).

### Directions
   * Document your work on the web and link to it below.  
   * Add a <b>copy</b> of your work to our shared Google Drive folder.
   * Post by <b>10AM on Monday morning, Feb 2nd</b>.  I will go through and select 3-5 assignments to review in class.

### Contribute at least 1 question to help direct what we discuss in class [Examples of Questions](https://github.com/ITPNYU/ICM-2014/wiki/Examples-Questions)

   * <b>Joseph Mango</b> how do I pass the randomGaussian() / standard deviation into a looped array without the ARRAY GOING OUT OF BOUNDS? Basically use the data to effect the array.
   * <b>Brett Stiller</b> I'm having trouble making instances of the same class aware of each other. ie my walker avoids itself. I want it to also avoid the other walkers.
   * <b>Nick</b> I'm struggling to understand the some of the logic in the self-avoiding walk example. I've printlined "ok" the lines right before and right after while(!ok) and the program enters the while loop if ok = false when it was initialized as false. Does while(!ok) not actually mean, while ok is different from what it just was? Does while(!ok) mean while ok is false? Via printline I've found that we only exit the while loop if have to evaluate "else" in the if/else statement in lines53-60.
   * <b>Cici Liu</b> I hava a question about 2D noise.I can understand 1D noise. For example, if there is the code"float xloc = map(noise(x),0,1,0,width);", I could know the noise(x) should be a float number between 0~1. But if there is a 2D noise, the code should be like "float xloc = map(noise(x,y),0,1,0,width);". So, here, how many value the noise(x,y) generate? The answer is one value. So, what the calculation process inside here? 
   * <b>Song</b> Is there supposed to be a discernible Perlin smoothness to [exercise 1.6 "implement acceleration with Perlin noise"?] (https://gist.github.com/SongHia/ae1b081e29e6f2ff95a0). Update: I see that I forgot to map the noise values. That said, I don't think I implemented this correctly, this just results in very rapid acceleration.
   * <b>Tigran</b> I would just like to hear a bit more about 2D noise.   


   *  <b>Gabriel</b> While working with various figures, what would be the most efficient way to add each one a different Perlin noise. 

   *  <b>Karthik</b> What are some applications of dot product of 2 Vectors and cross product of 2 Vectors. || If you could explain a little bit about acceleration towards a point.



### Post your work
   * [AV Sehyun Kim](http://kimsehyun.kr/#NOC_W01)
   * [Chrisanthy Surya](http://alilsegue.net/2015/02/01/a-play-of-probability/)
   * [Gabriel] (http://www.gandradep.com/?p=278)
   * [Joseph MANGO] (http://jmangoitp.com/perlin-noise-tests-in-3d/)
   * [Sergio] (http://itp.smorad.com/2015/02/random-walkers-vectors/)
   * [Sehwan] (http://thinkingclay.com/index.php/week1_-tree/) 
   * [Oryan] (http://www.oryan1.com/target-perlin-and-vector/) 
   * [Song] (http://www.songhitp.com/?p=428) 
   * [Brett Stiller](http://www.brettstiller.com/itpblog/self-avoiding-walker)
   * [Nick] (http://nickbratton.com/category/itp/nature-of-code/)
   * [CiCi](http://www.liuchangitp.com/random-walker/) 
   * [Stream](http://streamgao.com/?p=709)
   * [Edson] (https://medium.com/@edsonsoares/vector-basics-on-processing-aad95bb1f6f8) 
   * [Craig] (http://www.craigwentdigital.com/2015/02/nature-of-code-assignment-1-perlin-noise/) 
   * [Joanna](http://www.iamjoanna.com/blog/?p=280) 
   * [Tigran](http://itp.openthy.com/noc/2015/2/2/noc-1) 
   * [Karthik](http://www.karthikpatanjali.com/Blogs/week-1-the-soap-bubble-maker/)