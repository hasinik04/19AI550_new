# Ex.No: 10  Implementation of 2D/3D game AI-Based 3D Sheep Herding Game
### DATE:  10-12-2026                                                               
### REGISTER NUMBER : 212224240074


### AIM: 
To develop a 3D Sheep Herding Game in Unity using the Boids algorithm and AI-based steering behaviours.

### Algorithm:
```  
1. Create a New Unity Project: Open Unity Hub, select a new 3D project and name it SheepHerdingGame.
2. Create the Environment: In the Hierarchy, right-click → 3D Object → Plane. Add grass, trees, fences and a barn to design the farm environment.
3. Create the Player Object: Import a 3D dog model into the Hierarchy, rename it as PlayerDog and set its position using the Inspector panel.
4. Create the Sheep Objects: Import a 3D sheep model, duplicate it to create multiple sheep and arrange them in the farm environment.
5. Create the Goal Zone: Create a fenced enclosure and add a Box Collider. Enable the Is Trigger option to detect sheep entering the enclosure.
6. Create the C# Scripts: In the Project window, go to the Assets folder → Right-click → Create → C# Script.
7. Implement Player Movement: Write a script for sheepdog movement, sprinting and barking, and attach it to the player object.
8. Implement Sheep AI: Write a script for the Boids algorithm, including Separation, Alignment, Cohesion, Flee and Obstacle Avoidance behaviours.
9. Attach the Scripts: Drag and drop the SheepAI script onto each sheep object and assign the required references in the Inspector panel.
10. Create the User Interface: Add a Canvas to display the score, countdown timer, sheep counter and player controls.
11. Run the Game: Click the Play button and control the sheepdog to guide the sheep into the designated enclosure.
12. Stop the Program: Verify the game functionality and stop the execution.
```


### Program:


#### SheepAI.cs

```
using UnityEngine;

public class SheepAI : MonoBehaviour
{
    public Transform dog;
    public Transform[] sheep;
    public float speed = 3f;
    public float detectionRadius = 5f;

    void Update()
    {
        Vector3 separation = Vector3.zero;
        Vector3 alignment = Vector3.zero;
        Vector3 cohesion = Vector3.zero;
        Vector3 flee = Vector3.zero;
        int count = 0;

        foreach (Transform s in sheep)
        {
            if (s == transform) continue;

            float distance = Vector3.Distance(
                transform.position, s.position);

            if (distance < detectionRadius)
            {
                separation += (transform.position -
                    s.position) / Mathf.Max(distance, 0.01f);

                alignment += s.forward;
                cohesion += s.position;
                count++;
            }
        }

        if (count > 0)
        {
            alignment /= count;
            cohesion = cohesion / count - transform.position;
        }

        if (Vector3.Distance(transform.position,
            dog.position) < detectionRadius)
        {
            flee = (transform.position -
                dog.position).normalized * 3f;
        }

        Vector3 direction = separation + alignment
                            + cohesion + flee;

        direction.y = 0;

        if (direction.magnitude > 0.1f)
        {
            transform.rotation =
                Quaternion.LookRotation(direction);

            transform.position += direction.normalized
                * speed * Time.deltaTime;
        }
    }
}

```


### Output:


<img width="1536" height="888" alt="ChatGPT Image Dec 11, 2026, 10_09_08 AM" src="https://github.com/user-attachments/assets/bbecb9db-6b18-4392-8e18-bc3173e8dbd6" />


### Result:
Thus, the 3D Sheep Herding Game was developed using Unity and adopted Boids algorithm and steering behaviour-based AI technology.
