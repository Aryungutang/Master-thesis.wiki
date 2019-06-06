* Setting directory   
 
At first we tried to download the files Nets.py and TQ.py and work with them, but then we had problems with "from TQ import *". We downloaded the d3.v3.min.js and barData.js to Charts folder. We changed the extension of TQchart from "html" to "htm" (as Dasa did).   
It all did not help. Then we simply took all the files in Nets directory from Dasa and used them. 
```
>>> gdir = "C:/py"
>>> wdir = "C:/Users/Admin/Desktop/DISSER/temp"
>>> ddir = "C:/Users/Admin/Desktop/DISSER"
>>> cdir = "C:/Users/Admin/Desktop/DISSER/Charts"
>>> import sys, os, re, datetime, json
>>> sys.path = [gdir]+sys.path; os.chdir(wdir)
>>> from TQ import *
>>> from Nets import Network as N
```
* Loading the one-mode network based on reactions
```
>>> net2 = wdir+"/AA.json"
>>> net2
'C:/Users/Admin/Desktop/DISSER/temp/AA.json'
>>> AA = N.loadNetJSON(net2)
```
* Code with names does not work
```
>>> namesAA
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'namesAA' is not defined
```
* Code of info worked
```
>>> AA._info
{'simple': False, 'mode': 1, 'multirel': False, 'temporal': True, 'Network': 'AA', 'title': 'Twitter reactors and authors (gives a Like)', 'meta': [{'date': '2019', 'title': 'data collected', 'author': 'Aryuna Radnaeva', 'email': 'aryuna.radnaeva.95@gmail.com'}, {'date': 'Sat Jun  1 12:06:41 2019', 'title': 'saved from Nets to netsJSON'}], 'legends': {'Tlabs': {'9': 'Oct-11', '10': 'Nov-11', '11': 'Dec-11', '12': 'Jan-12', '13': 'Feb-12', '14': 'Mar-12', '15': 'Apr-12', '16': 'May-12', '17': 'Jun-12', '18': 'Jul-12', '19': 'Aug-12', '20': 'Sep-12', '21': 'Oct-12', '22': 'Nov-12', '23': 'Dec-12', '24': 'Jan-13', '25': 'Feb-13', '26': 'Mar-13', '27': 'Apr-13', '28': 'May-13', '29': 'Jun-13', '30': 'Jul-13', '31': 'Aug-13', '32': 'Sep-13', '33': 'Oct-13', '34': 'Nov-13', '35': 'Dec-13', '36': 'Jan-14', '37': 'Feb-14', '38': 'Mar-14', '39': 'Apr-14', '40': 'May-14', '41': 'Jun-14', '42': 'Jul-14', '43': 'Aug-14', '44': 'Sep-14', '45': 'Oct-14', '46': 'Nov-14', '47': 'Dec-14', '48': 'Jan-15', '49': 'Feb-15', '50': 'Mar-15', '51': 'Apr-15', '52': 'May-15', '53': 'Jun-15', '54': 'Jul-15', '55': 'Aug-15', '56': 'Sep-15', '57': 'Oct-15', '58': 'Nov-15', '59': 'Dec-15', '60': 'Jan-16', '61': 'Feb-16', '62': 'Mar-16', '63': 'Apr-16', '64': 'May-16', '65': 'Jun-16', '66': 'Jul-16', '67': 'Aug-16', '68': 'Sep-16', '69': 'Oct-16', '70': 'Nov-16', '71': 'Dec-16', '72': 'Jan-17', '73': 'Feb-17', '74': 'Mar-17', '75': 'Apr-17', '76': 'May-17', '77': 'Jun-17', '78': 'Jul-17', '79': 'Aug-17', '80': 'Sep-17', '81': 'Oct-17', '82': 'Nov-17', '83': 'Dec-17', '84': 'Jan-18', '85': 'Feb-18', '86': 'Mar-18', '87': 'Apr-18'}}, 'required': {'nodes': ['id', 'mode', 'lab'], 'links': ['n1', 'n2', 'type']}, 'directed': True, 'trace': [], 'time': (9, 87)}
```
* Code with names does not work
```
>>> names._AA
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'names' is not defined
```
* Then codes worked
```
>>> A = AA.nodes()
>>> list(A)[:10]
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
>>> ai = { AA._nodes[j][3]['lab']:i for i,j in enumerate (A)}
>>> AA._nodes[1]
[{}, {428: [7797], 18: [7798], 20: [7799], 96: [7800], 110: [7801]}, {2: [1], 20: [919, 4991, 5747], 80: [2319], 489: [4153, 7802], 66: [4161], 963: [7804], 206: [8536]}, {'lab': 'Ignat Bogdan', 'act': [[1, 999999999, 1]]}]
```
* This code helped to check the number of the node 
```
>>> ai = { v[3]['lab']: k for k,v in AA._nodes.items() }
>>> ai['Victor Korb']
198
```
* But we cannot create the link between nodes!
```
>>> AA._links[(ai['Victor Korb'],ai['Igor Zadorin'])][4]['tq']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: (198, 57) #57 is the number of Igor Zadorin, 198 is for Victor Korb   

>>> AA._links[(ai[198],ai[57])][4]['tq']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 198
>>> ai = { v[3]['lab']: k for k,v in AA._nodes.items() }
>>> ai['Igor Zadorin']
57
>>> BE = AA._links[(ai['Victor Korb'],ai['Igor Zadorin'])][4]['tq']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: (198, 57)
>>> AA._links[(ai['Victor Korb'],ai['Igor Zadorin'])][3]['tq']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: (198, 57)
>>> AA._links[(ai['Victor Korb'],ai['Igor Zadorin'])][2]['tq']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: (198, 57)
>>> AA._links[(ai['Victor Korb'],ai['Igor Zadorin'])][1]['tq']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: (198, 57)
>>> AA._links[(ai['Victor Korb'],ai['Igor Zadorin'])][5]['tq']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: (198, 57)
>>> AA._links[(ai['Victor Korb'],ai['Igor Zadorin'])][4]['tq']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: (198, 57)
>>> AA._links[(ai['Victor Korb'],ai['Igor Zadorin'])][5]['tq']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: (198, 57)
>>>
```