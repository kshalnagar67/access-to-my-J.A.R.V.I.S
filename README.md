import webbrowser
import tkinter as tk
import threading
import time

def open_site():
    webbrowser.open("https://www.bing.com/ck/a?!&&p=d088bf087e6d728bb4e53cae760b6ddef896d9d01b8f74ef9949e918cb9b8c8bJmltdHM9MTc3MzQ0NjQwMA&ptn=3&ver=2&hsh=4&fclid=0154d254-6980-6785-1308-c46168ff660f&psq=kshalnagar67&u=a1aHR0cHM6Ly9naXRodWIuY29tL2tzaGFsbmFnYXI2Ny9yaWNrcm9sbC1wcmFuaw")

def countdown():
    for i in range(5, 0, -1):
        print(f"Opening in {i} seconds...")
        time.sleep(1)
    open_site()

root = tk.Tk()
root.title("Web Launcher")

button = tk.Button(root, text="want to open the site?", command=lambda: threading.Thread(target=countdown).start())
button.pack(pady=20)

root.mainloop()



