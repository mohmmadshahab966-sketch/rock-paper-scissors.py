import random

options = ["حجر", "ورقة", "مقص"]

while True:
    user = input("اختر (حجر / ورقة / مقص) أو اكتب خروج: ")
    if user.lower() == "خروج":
        break
    if user not in options:
        print("❌ اختيار غير صحيح.")
        continue

    comp = random.choice(options)
    print(f"اختيار الحاسوب: {comp}")

    if user == comp:
        print("🔹 تعادل!")
    elif (user == "حجر" and comp == "مقص") or \
         (user == "ورقة" and comp == "حجر") or \
         (user == "مقص" and comp == "ورقة"):
        print("🏆 فزت!")
    else:
        print("😢 خسرت!")
