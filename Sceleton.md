import pygame

pygame.init()

WIDTH, HEIGHT = 800, 600
FPS = 60
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
FONT = pygame.font.SysFont('Times New Roman', 25)


x = 100
y = 100

screen = pygame.display.set_mode((WIDTH, HEIGHT))
clock = pygame.time.Clock()
old_time = pygame.time.get_ticks()
current_time = pygame.time.get_ticks()

run = True
while run:
    current_time = pygame.time.get_ticks()
    screen.fill(BLACK)
    text = FONT.render(str(current_time-old_time), 1, WHITE)
    screen.blit(text, (10, 10))

    pygame.draw.rect(screen, (255, 0, 0), (x, y, 50, 100))
    
    pygame.display.update()

    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT]:
        x -= 5
    elif keys[pygame.K_RIGHT]:
        x += 5


    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            run = False



    old_time = pygame.time.get_ticks()
    clock.tick(FPS)