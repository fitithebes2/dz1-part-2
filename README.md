# dz1-part-2
class BankAccount:
    def __init__(self, account_number, balance=0):
        self.account_number = account_number
        self.balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            print(f"На рахунок {self.account_number} зараховано {amount} грн. Поточний баланс: {self.balance} грн.")
        else:
            print("Сума для поповнення має бути більшою за 0.")

    def withdraw(self, amount):
        if amount > self.balance:
            print("Недостатньо коштів на рахунку.")
        elif amount <= 0:
            print("Сума зняття має бути більшою за 0.")
        else:
            self.balance -= amount
            print(f"З рахунку {self.account_number} знято {amount} грн. Поточний баланс: {self.balance} грн.")
