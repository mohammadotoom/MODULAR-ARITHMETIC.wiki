def extended_gcd(a, b):

    """

    Returns a tuple (r, x, y) such that r = gcd(a, b) = ax + by.

    """

    # Base case

    if b == 0:

        return (a, 1, 0)

    # Recursive case

    else:

        r, x_, y_ = extended_gcd(b, a % b)

        x, y = y_, x_ - (a // b) * y_

        return (r, x, y)


def chinese_remainder_theorem(congruences):


    """

    Solves a set of linear congruences using the Chinese Remainder Theorem.

    'congruences' is a list of tuples (a, n) where x ≡ a mod n.

    Assumes that the moduli are pairwise coprime.

    Returns the integer x such that x ≡ a mod N where N is the product of the moduli.

    """


    N = 1

    for _, n in congruences:

        N *= n

    x = 0

    for a, n in congruences:

        b = N // n

        _, m, _ = extended_gcd(b, n)

        x += a * b * m

    return x % N



congruences = [(2, 5), (3, 11), (5, 17)]

x = chinese_remainder_theorem(congruences)

a = x % 935

print("The solution is x ≡", x, "mod 935")

print("Therefore, a =", a)
