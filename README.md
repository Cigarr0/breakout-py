# breakout-py

import pygame

pygame.init()
largura = 800
altura = 600
#screen display
cu.pygame.display.set_mode((largura,altura))
pygame.display.set_caption("Breakout")
PRETO = (0,0,0) 
BRANCO = (255,255,255)
AZUL = (0,0,255)
VERMELHO = (255,0,0)
VERDE = (0,255,0)
AMARELO = (255,255,0)

clock = pygame.time.Clock()

rodando = True
while rodando
    for evento in pygame.event.get():
        if evento.type == pygame.QUIT;
            rodando = False

    
    cu.fill((BRANCO))

    pygame.display.flip()

    clock.tick(30)

pygame.quit

