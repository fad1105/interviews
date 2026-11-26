
```python
"""
EMPLOYEE PORTAL
----------------
We are building an internal employee portal for a company
with 50,000 employees.

An employee has: id, name, city, and a manager they report to.
The CEO has no manager.

Part 1: Design the Employee object structure.

Part 2: Implement:
  1) get_direct_reports(employee_id)
       -> all direct reports of the given employee
  2) get_org_chain(employee_id)
       -> chain of managers from employee up to the CEO
          e.g. SDE -> [Manager, Director, VP, CEO]
"""

from typing import List, Optional


# ---- Part 1: your Employee model here ----

class Employee:
    # TODO: define fields
    id: str
    name: str
    city: str
    manager_id: Optional[str]
    
    


# ---- Part 2: your service here ----

class OrgService:

    # TODO: decide how you store employees
    def __init__():
        manager_employee_dict: dict = {} # manager employee list map
        employee_dict: dict = {} # employee id : employee

    def get_direct_reports(self, employee_id: str) -> List["Employee"]:
        
        if not employee_id or not self.employee_dict.get(employee_id):
            return []
        
        employee_id_list: List[str] =  manager_employee_dict.get(employee_id)
        
        # TODO: use the repository for employee opration
        employee_list: List["Employee"] = []
        
        for emp_id in employee_id_list:
            employee_list.append(employee_dict.get(emp_id))
        
        return employee_list

    def get_org_chain(self, employee_id: str) -> List["Employee"]:
        
        if not employee_id :
            return []
            
        employee =  self.employee_dict.get(employee_id)
        
        if not employee: 
            return []
        
        manager_chain:List["Employee"] = []
        
        
        while(employee.manager_id):
            manager = self.employee_dict.get(employee.manager_id)
            manager_chain.append(manager)
            employee = manager
        
        return manager_chain
        
    
    def add_employee(self,id:str, name: str, city: str, manager_id: str):
        employee = Employee(
                    id=id,
                    name=name,
                    city=city,
                    manager_id=manager_id,
                    )
        
        
        self.employee_dict[id] = employee
        
        # Add employee id to manager employee map
        # TODO: add checks for employee already exist
        self.manager_employee_dict[manager_id].append(id)
        

                    


# ---- Optional: quick sanity check ----

if __name__ == "__main__":
    # ceo (no manager) <- vp <- manager <- sde
    # feel free to construct test data here
    org_service = OrgService()
    org_service.add_employee("1", "CEO",     "Seattle", None)
    org_service.add_employee("2", "VP",      "Seattle", "1")
    org_service.add_employee("3", "Manager", "Austin",  "2")
    org_service.add_employee("4", "SDE",     "Austin",  "3")
    org_service.add_employee("5", "SDE2",    "Austin",  "3")
```

Yes. Your core idea is good: store employees by ID for O(1) lookup and maintain a manager → direct reports index. But there are several Python/design issues to fix, especially if this is an LLD interview.

Main issues in your current code
Employee has type annotations but no constructor. Employee(...) will fail unless you use @dataclass.
OrgService.__init__() is missing self.
You create local variables in __init__ instead of instance variables:
manager_employee_dict = {}
employee_dict = {}

should be:
self.manager_employee_dict = {}
self.employee_dict = {}

get_direct_reports() references manager_employee_dict and employee_dict without self.
manager_employee_dict.get(employee_id) can return None, so iterating over it can fail.
self.manager_employee_dict[manager_id].append(id) fails when the manager has no existing entry.
manager_id should be Optional[str], because the CEO has no manager.
get_org_chain() should validate a broken manager reference. Currently it can append None and then crash.
add_employee() should validate:
duplicate employee ID
manager exists
only one CEO / no manager
potentially cycles
For LLD, I'd separate Entity, Repository, and Service responsibilities rather than having OrgService own all storage.

For an interview, I'd present it like this:

Writing
Employee Portal — Low-Level Design
from dataclasses import dataclass
from typing import Dict, List, Optional


# ============================================================
# Entity
# ============================================================

@dataclass(frozen=True)
class Employee:
    id: str
    name: str
    city: str
    manager_id: Optional[str] = None


# ============================================================
# Repository
# ============================================================

class EmployeeRepository:
    """
    Responsible only for storing and retrieving employees.
    """

    def __init__(self):
        # employee_id -> Employee
        self._employees: Dict[str, Employee] = {}

    def add(self, employee: Employee) -> None:
        if employee.id in self._employees:
            raise ValueError(f"Employee {employee.id} already exists")

        self._employees[employee.id] = employee

    def get(self, employee_id: str) -> Optional[Employee]:
        return self._employees.get(employee_id)

    def exists(self, employee_id: str) -> bool:
        return employee_id in self._employees

    def remove(self, employee_id: str) -> None:
        self._employees.pop(employee_id, None)


# ============================================================
# Organization Index
# ============================================================

class OrgIndex:
    """
    Maintains the manager -> direct reports relationship.

    manager_id -> [employee_id, employee_id, ...]
    """

    def __init__(self):
        self._reports: Dict[str, List[str]] = {}

    def add_report(self, manager_id: str, employee_id: str) -> None:
        self._reports.setdefault(manager_id, []).append(employee_id)

    def get_reports(self, manager_id: str) -> List[str]:
        return self._reports.get(manager_id, []).copy()

    def remove_report(self, manager_id: str, employee_id: str) -> None:
        reports = self._reports.get(manager_id)

        if not reports:
            return

        reports.remove(employee_id)

        if not reports:
            del self._reports[manager_id]


# ============================================================
# Organization Service
# ============================================================

class OrgService:

    def __init__(
        self,
        employee_repository: EmployeeRepository,
        org_index: OrgIndex,
    ):
        self._employee_repository = employee_repository
        self._org_index = org_index

    # --------------------------------------------------------
    # Add Employee
    # --------------------------------------------------------

    def add_employee(
        self,
        employee_id: str,
        name: str,
        city: str,
        manager_id: Optional[str] = None,
    ) -> Employee:

        if not employee_id:
            raise ValueError("Employee ID cannot be empty")

        if self._employee_repository.exists(employee_id):
            raise ValueError(
                f"Employee {employee_id} already exists"
            )

        # Non-CEO employee must have a valid manager
        if manager_id is not None:
            if not self._employee_repository.exists(manager_id):
                raise ValueError(
                    f"Manager {manager_id} does not exist"
                )

        employee = Employee(
            id=employee_id,
            name=name,
            city=city,
            manager_id=manager_id,
        )

        self._employee_repository.add(employee)

        if manager_id is not None:
            self._org_index.add_report(
                manager_id,
                employee_id,
            )

        return employee

    # --------------------------------------------------------
    # Get Direct Reports
    # --------------------------------------------------------

    def get_direct_reports(
        self,
        employee_id: str,
    ) -> List[Employee]:

        employee = self._employee_repository.get(employee_id)

        if employee is None:
            return []

        report_ids = self._org_index.get_reports(employee_id)

        reports = []

        for report_id in report_ids:
            employee = self._employee_repository.get(report_id)

            if employee is not None:
                reports.append(employee)

        return reports

    # --------------------------------------------------------
    # Get Organization Chain
    # --------------------------------------------------------

    def get_org_chain(
        self,
        employee_id: str,
    ) -> List[Employee]:

        employee = self._employee_repository.get(employee_id)

        if employee is None:
            return []

        chain = []

        current_employee = employee

        while current_employee.manager_id is not None:

            manager = self._employee_repository.get(
                current_employee.manager_id
            )

            if manager is None:
                raise ValueError(
                    f"Manager {current_employee.manager_id} "
                    f"does not exist"
                )

            chain.append(manager)

            current_employee = manager

        return chain


# ============================================================
# Example
# ============================================================

if __name__ == "__main__":

    repository = EmployeeRepository()
    org_index = OrgIndex()

    org_service = OrgService(
        repository,
        org_index,
    )

    # CEO
    org_service.add_employee(
        "1",
        "CEO",
        "Seattle",
    )

    # CEO -> VP
    org_service.add_employee(
        "2",
        "VP",
        "Seattle",
        "1",
    )

    # VP -> Manager
    org_service.add_employee(
        "3",
        "Manager",
        "Austin",
        "2",
    )

    # Manager -> SDE
    org_service.add_employee(
        "4",
        "SDE",
        "Austin",
        "3",
    )

    # Manager -> SDE2
    org_service.add_employee(
        "5",
        "SDE2",
        "Austin",
        "3",
    )

    # --------------------------------------------------------
    # Direct reports
    # --------------------------------------------------------

    reports = org_service.get_direct_reports("3")

    print("Direct reports of Manager:")
    for employee in reports:
        print(employee.name)

    # Output:
    # SDE
    # SDE2

    # --------------------------------------------------------
    # Org chain
    # --------------------------------------------------------

    chain = org_service.get_org_chain("4")

    print("\nOrg chain for SDE:")
    for employee in chain:
        print(employee.name)

    # Output:
    # Manager
    # VP
    # CEO

Class Responsibilities
Employee

Represents the employee entity.

Employee
---------
id
name
city
manager_id


The manager_id is enough to represent the upward relationship.

EmployeeRepository

Responsible for employee storage and lookup.

employee_id -> Employee


This gives us O(1) average lookup by employee ID.

OrgIndex

Maintains the reverse relationship:

manager_id -> [direct_report_id1, direct_report_id2, ...]


This is important because if we only stored manager_id inside Employee, finding all direct reports would require scanning all 50,000 employees.

OrgService

Contains the business operations:

Add employee
Get direct reports
Get organization chain

It coordinates the repository and index rather than directly managing the data structures.

Complexity

Let:

N = total employees
K = number of direct reports
H = height of the organization tree
add_employee()
Employee lookup: O(1)
Insert employee: O(1)
Add to manager index: O(1) amortized

Overall: O(1)

get_direct_reports()
Find employee: O(1)
Find report IDs: O(1)
Fetch K employees: O(K)

Overall: O(K)

get_org_chain()

We walk from employee → manager → ... → CEO.

Overall: O(H)

For a company with 50,000 employees, this is much better than scanning the entire employee list for every request.

Design choice

The key design decision is maintaining two data structures:

EmployeeRepository

employee_id
     |
     v
  Employee


and

OrgIndex

manager_id
     |
     v
[report_id, report_id, ...]


This gives efficient access in both directions:

Employee
   |
   | manager_id
   v
Manager


and

Manager
   |
   | OrgIndex
   v
Direct Reports


This is a good fit for an organization hierarchy because the data naturally forms a tree, assuming every employee has at most one manager and there is exactly one CEO.

:::

### One important interview improvement

I would **not over-engineer this immediately**. If the interviewer asks a basic LLD question, start with just:

```text
Employee
EmployeeRepository
OrgService


Then explain:

"For get_direct_reports() to be efficient, I'd maintain a manager → reports index. If we expect frequent organizational changes, I'd encapsulate that index behind an OrgIndex class."

That demonstrates that you're thinking about responsibility, encapsulation, complexity, and scalability, rather than simply writing a couple of dictionaries.

One further thing I'd discuss in a real interview is concurrency/consistency: EmployeeRepository and OrgIndex need to be updated atomically, otherwise an employee could exist in the repository but be missing from the manager's report index.
```

