def  quad_res():

    p = 29

    c = [14,6,11]

    print(min(i for i in range(p) if pow(i,2,p) in c))

def main():

    quad_res()

main()
