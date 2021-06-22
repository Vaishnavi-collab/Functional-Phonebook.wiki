from tkinter import *
import sqlite3
from tkinter import messagebox

con = sqlite3.connect('database.db')
cur = con.cursor()

class AddPeople(Toplevel) :
    def __init__(self) :
        Toplevel.__init__(self)
        
        self.geometry('650x650+600+200')
        self.title('Add People')
        self.resizable(False, False)

        #frames
        self.top = Frame(self, height = 150, bg = '#d7ccdb')
        self.top.pack(fill=X)
        
        self.bottom = Frame(self, height = 500, bg = '#5896a1' )
        self.bottom.pack(fill = X)
        
        #top frame design
        self.top_image = PhotoImage(file = r'C:\Users\pc\Functional Phonebook\add.png')
        self.top_image_label = Label(self.top, image = self.top_image, bg = 'white')
        self.top_image_label.place(x = 120, y = 40)
        
        self.heading = Label(self.top, text = 'Add New Contact', font = 'cambria 25 bold', fg = '#659e64')
        self.heading.place(x = 250, y = 50)

        #name
        self.label_name = Label(self.bottom, text="  Name ", font='cambria 18 bold', fg='#57513f', bg='white')
        self.label_name.place(x=50, y=50)

        self.entry_name = Entry(self.bottom, width=50, bd=5)
        self.entry_name.insert(0, 'Enter Your Name Here!')
        self.entry_name.place(x=200, y=50)

        #email
        self.label_email = Label(self.bottom, text=" E-Mail ", font='cambria 18 bold', fg='#57513f', bg='white')
        self.label_email.place(x=50, y=100)

        self.entry_email = Entry(self.bottom, width=50, bd=5)
        self.entry_email.insert(0, 'Enter Your E-Mail Here!')
        self.entry_email.place(x=200, y=100)

        #phone
        self.label_phone = Label(self.bottom, text="Contact No.", font='cambria 18 bold', fg='#57513f', bg='white')
        self.label_phone.place(x=50, y=150)

        self.entry_phone = Entry(self.bottom, width=50, bd=5)
        self.entry_phone.insert(0, 'Enter Your Contact No. Here!')
        self.entry_phone.place(x=200, y=150)

        #address
        self.label_address = Label(self.bottom, text=" Address ", font='cambria 18 bold', fg='#57513f', bg='white')
        self.label_address.place(x=50, y=200)

        self.entry_address = Entry(self.bottom, width=50, bd=5)
        self.entry_address.insert(0, 'Enter Your Address Here!')
        self.entry_address.place(x=200, y=200)

        #button
        button = Button(self.bottom, text=" Add to Contacts ", font='cambria 20 bold', fg='#415e49', bg='white', command=self.add_people)
        button.place(x=250, y=380)

    def add_people(self) :
        name = self.entry_name.get()
        email = self.entry_email.get()
        phone = self.entry_phone.get()
        address = self.entry_address.get()

        if name and email and phone and address != " ":
            try:
                query = "insert into 'phonebook' (person_name, person_email, person_phone, person_address) values(?,?,?,?)"
                cur.execute(query, (name, email, phone, address))
                messagebox.showinfo("Success", "Contact Added!")
                con.commit()
            except Exception as e:
                messagebox.showerror("Error", str(e))
        else :
            messagebox.showerror("Error!", "Kindly fill all fields", icon = 'warning')