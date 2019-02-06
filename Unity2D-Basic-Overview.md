# Documentation
[Unity Documentation](https://docs.unity3d.com/Manual) is very thorough and should be the fist source of information when working on new things.

All functional assets purchased through the asset store are required to have documentation. If you are working with a new asset from the asset store (even if it's Unity owned), it is a good idea to read through the documentation.

# Development Process

Development process for new programmers is often viewed as _unimportant_ and that it _comes naturally_. While it is often more fun to jump right into coding, 

When building my own code (in Unity, Python, or any language/framework), I like to develop in the following order:

1. **Design and document**
2. **Comment high-level functionality**
3. (optional) **Solution design**
4. **Code**

This order forces some good habits that all developers should strive to have.

## **Designing and Documenting** 
Designing and Documenting your code first allows you to architect the functional parts before getting into the nitty gritty development. Story-boarding is a common method used to design. Documentation should include all moving parts, and how they are expected to interact with one another. If you establish what your parts are before you start trying to make them, you will reduce future refactoring and rewriting. To even further minimize your need to refactor and rewrite code, you should try to follow the [S.O.L.I.D. principles of object oriented programming](https://en.wikipedia.org/wiki/SOLID).

## **Commenting** 
Commenting your code second allows you to flesh out your design and ensure that it's doable. Writing 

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

This allows us to have a high-level view of the code before we get into the complexities. We comment all of our codependent code first to suss the final design. Additionally, these comments should remain in the code so that we don't have to re-interpret it when we come back and look at it later. **Comments are not valuable because they can be written quickly. They are valuable because they can be changed or refactored quickly, and they provide a easy-to-read snapshot of the logical functionality of the code.** Commenting first costs a small amount of time up front, but provides a well-rounded template to develop from.

## **Solution Design** 
Solution Design is an optional step that can be skipped for simpler code, but is highly-suggested for more complex or highly interdependent code. During solution design, comments should be used to design solutions, taking into account their inputs, outputs, efficiency, and external dependencies. There should almost always be multiple solutions.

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
