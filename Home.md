
# Online Python - IDE, Editor, Compiler, Interpreter

def apply_percentage(sum, perc):
    return (1+perc/100)*sum, perc/100*sum

suma = int(input('Enter suma: ')) 
perioade = int(input('Enter perioade : '))
luni_perioada = []
proc_perioada = []
for i in range(0, perioade):
    luni_perioada.append(int(input(f'Enter perioada (luni) seria [{i+1}]: ')))
    proc_perioada.append(float(input(f'Enter procent perioada din seria [{i+1}]: ')))
total_luni = 0
for j in range (0, perioade):
    luni = luni_perioada[j]
    proc = proc_perioada[j]
    for i in range(0,luni):
        total_luni = total_luni+1
        nSuma, dobanda = apply_percentage(suma, proc)
        print(f'Dupa luna [{total_luni}] -> vei avea suma:  {nSuma} euro, from old suma {suma} + dobanda lunara {dobanda}')
        suma = nSuma
