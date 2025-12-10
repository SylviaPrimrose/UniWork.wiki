Welcome to the UniWork wiki!
Ned's Contributions:

Monday 1st December, Created the first draft of the barrier code:
import pygame 

# Define a Block class that represents a barrier in the game 

class Block(pygame.sprite.Sprite): 

    def __init__(self, x, y): 

        super().__init__() 

        self.image = pygame.Surface((3, 3)) 

        self.image.fill((243,216,63)) 

        #deternmines position of the barrier 

        self.rect = self.image.get_rect(topleft= (x.y)) 

     

#The barrier grid where 1 represents a barrier and 0 represents empty space 

grid = [ 

    [0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0], 

    [0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0], 

    [0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0], 

    [0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0], 

    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], 

    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], 

    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], 

    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], 

    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], 

    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], 

    [1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1], 

    [1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1], 

    [1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1], 

    [1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1]] 

 

class Obstacle: 

    def __init__(self): 

        self.blocks_group = pygame.sprite.Group() 

        for row in range(len(grid)): 

            for col in range(len(grid[row])): 

                if grid[row][col] == 1: 

                    pos_x = x + col * 3 

                    pos_y = y + row * 3 

                    block = Block(pos_x, pos_y) 

                    self.blocks_group.add(block) 
Monday 8th December: Displayed barriers in the main code:
# -------------------- BARRIER SYSTEM --------------------

class Block(pygame.sprite.Sprite):
    def __init__(self, x, y):
        super().__init__()
        self.image = pygame.Surface((3, 3))
        self.image.fill((0, 255, 0))
        self.rect = self.image.get_rect(topleft=(x, y))


grid = [
    [0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0],
    [0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0],
    [0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0],
    [0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0],
    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1],
    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]
]


class Obstacle:
    def __init__(self, x, y):
        self.blocks_group = pygame.sprite.Group()

        for row in range(len(grid)):
            for col in range(len(grid[row])):
                if grid[row][col] == 1:
                    bx = x + col * 3
                    by = y + row * 3
                    self.blocks_group.add(Block(bx, by))




# ----------- CREATE BARRIERS START -----------
obstacles = []
obstacles.append(Obstacle(60, 350))
obstacles.append(Obstacle(200, 350))
obstacles.append(Obstacle(340, 350))
# ----------- CREATE BARRIERS END -----------


# Draw Barriers
    for obs in obstacles:
        obs.blocks_group.draw(screen)





Tuesday 9th December: Added collision and destruction to the barriers:

# bullet hits barrier
        for obs in obstacles:
            for block in list(obs.blocks_group):
                if a_bullet.rect.colliderect(block.rect):
                    obs.blocks_group.remove(block)
                    bullets.remove(a_bullet)
                    break

# Enemy bullet hits barrier
        for obs in obstacles:
            for block in list(obs.blocks_group):
                if bullet.rect.colliderect(block.rect):
                    obs.blocks_group.remove(block)
                    invader_bullets.remove(bullet)
                    break