# From-Orders-to-Shortest-Maps
This is a group project for our course 'Data Structures and Algorithm'. This code is capable of taking inputs from the user and provides a list according to the time the user placed the order, and in that specific order what will be the shortest path is also shown. Along with the path the item to be delivered is show and the price to be collected.

*Disclaimer*
This program takes the assumption, for e.g. there are less than 50 number of places in city Karachi, and every places has its own coordinates (a similar way how our 'Google Maps' work). Input is not validated, hence the program might not work if the data might not sync with the program (for e.g. if there is an integer as an input instead of a string or vice versa).

The code will run on computers with python idle installed either as a separate software, for e.g. 'IDLE', or as an extension on a parent software, for e.g. 'Visual Studio Code'.

However, ther might be an issue even when above mentioned software is installed. Since the code uses 'tkinter' library for GUI (Graphical User Interface). The user might first look online to add the specific library (if not) to run the code successfully.

As a feature of this project the code generates a file named as 'inputfile2.0'. This file is being generated as a proof for the user to refer, whenever there is an ambiguity with the orders delivered. The file also gets deleted once a new file is requested or the user wants to run the whole program again. This was made to make the code space efficient. A practical situation was integrated as a website owner might want to just refer the data at the end of the day and dont need the file again. The user who wants to save the file can simply remove the two line that incorporate 'os' (Miscellaneous operating system interfaces) library in the code. (this library is usually with the package of the sofware).

The number of input is dependent on a self counter. This can be controlled by the user where it can stop at a particular number of order. The code works fine with orders within 100. After this limit if the computer ios able to process the code in a particular time frame easily, its perfectly fine to work with it.

Steps to run the code:
1. Creat a file in your enviroment (for e.g. VS code in my case). And save it in the same location you want your input data to be stored.
2. Write the code provided.
3. Run the code.
4. There will be a window asking for details reagarding the orders.
5. The following cells should have specified data entered in the cell. 
6. 'Coordinate' cell as a tuple with two integer values (less than 1500). And 'address' cell should have location from the list of edges only. 
7. Fill all the cells and click submit. And remember to take enter locations with their cordiantes as wriiten in the commented data.
8. The shortest path will be automatically opened in a new window while the input window will be closed. 
9. And there you go, most optimum path to rach every customer on first come first basis.

By Ghufran And Bilwal.

---

## Additional Project Notes

### About the Project

This is a group project by Ghufran and Bilwal for the Data Structures and Algorithms course. It is a Python application with a Tkinter interface that records delivery orders, sorts them by the date they were placed, and draws the delivery route between customer locations in Karachi.

I am maintaining the documentation in this repository so that the project is easier to run and understand.

### Repository Structure

```text
From-Orders-to-Shortest-Maps/
  README.md
  src/
    orders_to_shortest_maps.py
```

The program was previously saved as `Program Code` in the root of the repository. It has been moved to `src/orders_to_shortest_maps.py` without changing its contents.

### How to Run the Updated Layout

Use Python 3 with Tkinter installed. From the root of the repository, run:

```bash
cd src
python3 orders_to_shortest_maps.py
```

1. Enter the customer, order, and contact details, then click **Submit**.
2. The current code closes the input window after **two** submissions and saves them to `input_data2_0.txt` in the current working directory.
3. The map window then shows the delivery order and animates the route.

Enter coordinates as two numbers separated by a comma, for example `300,400`. The saved coordinate text is split on commas without removing parentheses, so do not include parentheses. Use unique customer names, dates in day-month-year format, and addresses taken exactly from `edges_users` in the code, such as `DHA` and `clifton`.

### How the Code Works

1. **Input:** The `InputWindow` class collects order details and writes them to a local text file.
2. **Data storage:** The program reads that file into dictionaries containing each customer's order and contact details.
3. **Sorting:** Selection sort orders the customers by the date stored in `OrderPlaced`.
4. **Graph:** Each customer is a node. An edge connects two customers when their addresses are directly connected in the predefined list of Karachi neighborhoods. The edge weight is the straight-line distance between the coordinates entered for those customers.
5. **Shortest path:** Dijkstra's algorithm, using a priority queue from Python's `heapq` library, finds the shortest path between consecutive customers in the sorted delivery order.
6. **Display:** Tkinter animates a rider along the path and displays the delivered item and the price to collect.

### Differences Between the Original README and the Current Code

The original README above describes an earlier stage of the program. In the current code:

- The input file is named `input_data2_0.txt`. The program only deletes a different file, `user_info.txt`, and overwrites `input_data2_0.txt` on each completed run.
- The input window closes automatically after two submissions.

### Limitations and Possible Improvements

- Input validation is limited, and the saved data is read back using `eval()`. A safer format such as JSON would be better.
- Dates are compared as strings, starting with the day, rather than as actual calendar dates.
- The route visits customers between whom an edge exists in this example graph. If two consecutive customers are not connected, the path drawing does not handle the missing route cleanly.
- The route follows the order in which orders were placed. It does not calculate the single shortest route through all customers.

Possible improvements include adding input validation, parsing dates with `datetime`, allowing the user to finish after any number of orders, and separating the interface, data handling, and routing code into different modules.
