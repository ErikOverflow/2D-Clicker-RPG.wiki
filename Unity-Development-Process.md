# Development Process

Development process for new programmers is often viewed as _unimportant_ and that it _happens automatically_. While it is often more fun to jump right into coding, for long-term projects it pays significant dividends to follow a robust process.

When building my own code (in Unity, Python, or any language/framework), I like to develop in the following order:

1. **Architectural Design**
2. **Comment high-level functionality**
3. (optional) **Solution design**
4. **Code**

## **Designing architecture** 
Designing architecture first allows you to establish connections between functional game objects before getting into the nitty gritty development. Story-boarding is a common method used to design a game and can act as a proxy for architectural design if emphasis is put on individual moving parts of your game during this phase. This will reduce future needs to refactor and rewrite. To even further minimize your need to refactor and rewrite code, you should try to follow the [S.O.L.I.D. principles of object oriented programming](https://en.wikipedia.org/wiki/SOLID) throughout your entire development process.

## **Commenting** 
Commenting your code allows you to flesh out your design and templating your script/project as a whole. Writing 

~~~
private void Update()
{
    //If a player presses the space bar, add upward force to the rigid body
}
~~~

is easier to rewrite and refactor than

~~~
private void Update()
{
    if(Input.GetKeyDown(KeyCode.Space)
    {
        rb2d.AddForce(Vector2.up * jumpForce)
    }
}
~~~

If we want to limit the character to only be able to jump from the ground, we can simply add more comments or modify the original:

~~~
private void Update()
{
    //Check to see if player is on the ground first, then:
    //If a player presses the space bar, add upward force to the rigid body
}
~~~

As you can imagine, if I started to write and expand the code for this logic it would continually become more and more complex to refactor and rewrite.

This allows us to have a high-level view of the code before we get into the complexities. We comment all of our codependent code first to suss the final design. These comments can and should remain in the code so that we don't have to re-interpret it when we come back and look at it later. **Comments are not valuable because they can be written quickly. They are valuable because they can be changed or refactored quickly.** They also provide a easy-to-read snapshot of the logical functionality of the code. _Commenting first costs a small amount of time up front, but provides a well-rounded template to develop from._

## **Solution Design** 
Solution Design is an optional step that can be skipped for simpler code, but is highly-suggested for more complex or highly interdependent code. During solution design, comments should be translated into potential solutions, taking into account their inputs, outputs, efficiency, and external dependencies. There will almost always be multiple solutions.

In our commented example above, we see that our Update() method needs to check if a player is grounded. There are many solutions to check for this, and each one will have an input and an output. We can:

1. Use a raycast to check for objects a configurable distance beneath the player.
2. Use Monobehaviour collision methods to flip a class-level isGrounded variable.
3. Use a CoRoutine to reground the player after X seconds.

Each solution will technically work, but they all have drawbacks to gameplay or performance. If I chose solution 1, I would likely look back at my commented solution and notice some inefficiencies in my code.

~~~
private void Update()
{
    //Check to see if player is on the ground first, then:
    //If a player presses the space bar, add upward force to the rigid body
}
~~~

If I check to see if the player is on the ground first, then I'll be raycasting every single frame (since I'm checking grounded state before input). Since I did not write the code yet, I can easily change the commented design to:

~~~
private void Update()
{
    //If a player presses the space bar, then:
    //If a player is grounded, add upward force to the rigid body
}
~~~

## **Code**

Now my grounded check is only executed after the space bar is pressed (limiting my raycasts to jump attempts only). Now that I have a solution design, I can write my finalized code. The final code output is very short, but I saved myself the need to refactor inefficient code and I have established the dependencies of this script.

~~~
[SerializeField]
private float raycastDistance;
private void Update()
{
    //If a player presses the space bar, then:
    if(Input.GetKeyDown(KeyCode.Space)
    {
        //If a player is grounded, add upward force to the rigid body
        RaycastHit2D hit = Physics2D.Raycast(transform.position, Vector2.down, raycastDistance);        
        if (hit.collider != null)
        {
            rb2d.AddForce(Vector2.up * jumpForce)
        }
    }
}
~~~

## **Last words**

As I continue to update and refactor my code, I follow this process. This can slightly slow down development for the perfect coder, but for those who are prone to make mistakes (most people) this should provide a less frustrating development and refactoring process.