def gcd(a,b):

    while b != 0:

        t=a%b

        a=b # swap

        b=t # if a<b

    return a

def main():

    x=66528

    y=52920



    
    print(gcd(x,y))
main()