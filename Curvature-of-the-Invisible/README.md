# The Curvature of the Invisible

> Stiffness feels like a property of matter: something you can press,
> bend, measure. Yet it can be read as the shape of something you will
> never touch: the landscape of energy.

**The idea.** Given the total potential energy Π(u) of a structure,
equilibrium is where the gradient vanishes, and stiffness is the
curvature of the landscape around that point:

    ∇Π = 0        (equilibrium)
    K = ∇²Π       (stiffness = Hessian)

A stiff structure sits in a narrow, steep valley: a small displacement
costs a lot of energy. A compliant one sits in a wide, shallow basin.

## Path

| #  | System             | What you see |
|----|--------------------|--------------|
| 01 | Single spring      | k is the curvature of a parabola; the load f only moves the bottom of the valley |
| 02 | Two springs        | K becomes a symmetric matrix; eigenvalues are the stiff and soft directions |
| 03 | Taylor expansion   | plane (1st order) vs paraboloid (2nd order): the Hessian measures the gap |
| 04 | Rigid-body motions | a zero eigenvalue is a perfectly flat valley |
| 05 | Nonlinearity       | double well, tangent stiffness, loss of stability |

## Beyond mechanics
Free vibrations, economic order quantity, Markowitz portfolios,
Ornstein-Uhlenbeck mean reversion: same landscape, different names.

## Run
    pip install -r requirements.txt
    python 01_single_spring.py
