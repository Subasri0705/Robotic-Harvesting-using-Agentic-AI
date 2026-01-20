# import random
import time

# ---------- Environment ----------
class Field:
    def __init__(self, size):
        self.size = size
        # 1 = crop available, 0 = empty
        self.grid = [[random.choice([0, 1]) for _ in range(size)] for _ in range(size)]

    def display(self):
        for row in self.grid:
            print(row)
        print()

    def harvest(self, x, y):
        if self.grid[x][y] == 1:
            self.grid[x][y] = 0
            return True
        return False


# ---------- Agent (Robot) ----------
class HarvestRobot:
    def __init__(self, name, field):
        self.name = name
        self.field = field
        self.x = random.randint(0, field.size - 1)
        self.y = random.randint(0, field.size - 1)
        self.harvest_count = 0

    # Agent decides where to move
    def move(self):
        dx = random.choice([-1, 0, 1])
        dy = random.choice([-1, 0, 1])

        self.x = max(0, min(self.field.size - 1, self.x + dx))
        self.y = max(0, min(self.field.size - 1, self.y + dy))

    # Agent performs action
    def act(self):
        if self.field.harvest(self.x, self.y):
            self.harvest_count += 1
            print(f"{self.name} harvested at ({self.x},{self.y})")

    def status(self):
        print(f"{self.name} -> Position: ({self.x},{self.y}), Harvested: {self.harvest_count}")


# ---------- Multi-Agent System ----------
def simulate():
    field = Field(size=5)
    robots = [
        HarvestRobot("Robot-A", field),
        HarvestRobot("Robot-B", field),
        HarvestRobot("Robot-C", field)
    ]

    print("Initial Field:")
    field.display()

    # Simulation steps
    for step in range(10):
        print(f"--- Step {step+1} ---")
        for robot in robots:
            robot.move()
            robot.act()
            robot.status()
        print()
        time.sleep(0.5)

    print("Final Field:")
    field.display()

    print("Harvest Summary:")
    for robot in robots:
        print(robot.name, "harvested", robot.harvest_count, "crops")


# ---------- Run ----------
simulate()
