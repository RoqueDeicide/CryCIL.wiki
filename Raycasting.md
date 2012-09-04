Ray.Cast steps through the entity grid and raytraces entities, and serves as a way to easily determine distances, collisions (For example for rifles) and more.

Example
Lets say that you have rifle with the barrel at 12, 50, 128, and shoot it upwards. (lets say 0, 0, 100)

	RaycastHit rayHit;
 
	var rifleBarrelPosition = new Vec3(12, 50, 128);
 
	var numHits = Ray.Cast(rifleBarrelPosition, new Vec3(0, 0, 100), out rayHit);
 
	// Check if we hit something
	if(numHits > 0)
	{
		// Draw a red sphere at the hit point for three seconds
		Debug.DrawSphere(rayHit.Point, 0.3f, Color.Red, 3.0f);
	} 