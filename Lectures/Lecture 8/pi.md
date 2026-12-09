
#Monte Carlo Estimation of PI in Python

import random as r
import math as m

#Number of darts that land inside.
inside = 0
#Total number of darts to throw.
total = 1000

#Iterate for the number of darts.
for i in range(0, total):
  #Generate random x, y in [0, 1].
  x2 = r.random()**2
  y2 = r.random()**2
    # Increment if inside unit circle.
    if m.sqrt(x2 + y2) < 1.0:
      inside += 1

#inside / total = pi / 4
pi = (float(inside) / total) * 4

#Is it works!
print(pi)



---

num_points = 1000
points = np.random. random((num_points, 2))
center = np.array ([0.5,0.5])
n_circle =
r=0.5
for point in points:
  px, py = point
  cx, cy = center
  dist = np.sqrt ( (px-cx)**2 + (py-cy)**2)
  if dist <= r:
    n_circle +=1
pi = 4 * (n_circle/num_points)
print (pi)



