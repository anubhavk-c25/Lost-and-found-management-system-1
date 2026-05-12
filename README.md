# ---------------------------------------------------------
# 1. THE SYSTEM SETUP (Defining the logic)
# ---------------------------------------------------------
class LostAndFoundSystem:
def __init__(self):
self.lost_items_db = []
self.found_items_db = []
self.lost_counter = 1
self.found_counter = 1

def report_lost_item(self, name, description, location, contact):
item = {"id": f"L-{self.lost_counter}", "name": name, "description": description,
"location": location, "contact": contact}
self.lost_items_db.append(item)
self.lost_counter += 1
print(f" PROCESS 1 COMPLETE: Item '{name}' added to Lost Database.")

def register_found_item(self, name, description, location, contact):
item = {"id": f"F-{self.found_counter}", "name": name, "description":
description, "location": location, "contact": contact}
self.found_items_db.append(item)
self.found_counter += 1
print(f" PROCESS 2 COMPLETE: Item '{name}' added to Found Database.")

def match_items(self, search_keyword):
print(f"\n--- PROCESS 3: MATCHING RESULTS FOR '{search_keyword}' ---")
combined_db = self.lost_items_db + self.found_items_db
found_any = False
for item in combined_db:
if search_keyword.lower() in item['name'].lower() or search_keyword.lower() in
item['description'].lower():

print(f" MATCH FOUND: {item['name']} ({item['id']}) | Location:
{item['location']} | Contact: {item['contact']}")
found_any = True
if not found_any:
print(" No matches found.")

# ---------------------------------------------------------
# 2. AUTOMATIC EXECUTION (The part that makes things "happen")
# ---------------------------------------------------------
# Initialize the system
my_project = LostAndFoundSystem()

print("--- STARTING SYSTEM TEST ---")

# Step 1: Simulate Process 1 (User reports lost item)
my_project.report_lost_item("iPhone 15", "Black case, cracked screen", "Cafeteria",
"user@mail.com")

# Step 2: Simulate Process 2 (Admin registers found item)
my_project.register_found_item("iPhone", "Black phone found near coffee machine",
"Cafeteria", "admin@desk.com")

# Step 3: Simulate Process 3 (Matching)
my_project.match_items("iPhone")

print("\n--- TEST FINISHED ---")
