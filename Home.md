class Cats:
    def __init__ (self, name, age, breed, gender):
        self.name = name
        self.age = age
        self.breed = breed
        self.gender = gender


Cat1 = Cats(name = 'Murchik', age = 5, breed = 'Abissinskaya', gender = 'Boy')
Cat2 = Cats(name = 'Millachka', age = 6, breed = 'Baliyskaya', gender = 'Girl')
Cat3 = Cats(name = 'Belosnezhka', age = 3, breed = 'Aziatckaya', gender = 'Girl')


print('Cat 1: ')
print(' ')

print('Name:', Cat1.name)
print('Age:', Cat1.age)
print('Breed:', Cat1.breed)
print('Gender:', Cat1.gender)

print(' ')
print(' ')

print('Cat 2: ')
print(' ')

print('Name:', Cat2.name)
print('Age:', Cat2.age)
print('Breed:', Cat2.breed)
print('Gender:', Cat2.gender)

print(' ')
print(' ')

print('Cat 3: ')
print(' ')

print('Name:', Cat3.name)
print('Age:', Cat3.age)
print('Breed:', Cat3.breed)
print('Gender:', Cat3.gender)
