import pygame
import sys

CELL = 60
BOARD_SIZE = 8
WIDTH = CELL * BOARD_SIZE
HEIGHT = CELL * BOARD_SIZE + 60
FPS = 30

WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
BG = (200, 210, 230)
GEESE_COLOR = (200, 50, 50)
FOX_COLOR = (50, 50, 200)
HIGHLIGHT = (50, 200, 50)

pygame.init()
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Fox and Geese - Ido Katzav")
clock = pygame.time.Clock()
font = pygame.font.SysFont('arial', 24)
big_font = pygame.font.SysFont('arial', 60)

cross_positions = {
    (0, 3), (0, 4), (0, 5),
    (1, 3), (1, 4), (1, 5),
    (2, 1), (2, 2), (2, 3), (2, 4), (2, 5), (2, 6), (2, 7),
    (3, 1), (3, 2), (3, 3), (3, 4), (3, 5), (3, 6), (3, 7),
    (4, 1), (4, 2), (4, 3), (4, 4), (4, 5), (4, 6), (4, 7),
    (5, 3), (5, 4), (5, 5),
    (6, 3), (6, 4), (6, 5)
}

def init_board():
    board = [[None for _ in range(BOARD_SIZE)] for _ in range(BOARD_SIZE)]
    geese_positions = [
        (2, 1), (2, 7),
        (3, 1), (3, 7),
        (4, 1), (4, 2), (4, 3), (4, 4), (4, 5), (4, 6), (4, 7),
        (5, 3), (5, 4), (5, 5),
        (6, 3), (6, 4), (6, 5)
    ]
    for r, c in geese_positions:
        board[r][c] = 'G'
    board[2][4] = 'F'
    return board

board = init_board()
turn = 'G'
selected = None
board_history = []
animation_frame = 0

def board_to_string():
    """Convert board state to string for comparison"""
    return ''.join([''.join([str(cell) if cell else '.' for cell in row]) for row in board])

board_history.append(board_to_string())

def draw_board():
    screen.fill((205, 133, 63))

    for r, c in cross_positions:
        x = c * CELL + CELL // 2
        y = r * CELL + CELL // 2
        if (r, c + 1) in cross_positions:
            pygame.draw.line(screen, WHITE, (x, y), (x + CELL, y), 3)
        if (r + 1, c) in cross_positions:
            pygame.draw.line(screen, WHITE, (x, y), (x, y + CELL), 3)
        if (r, c + 1) in cross_positions and (r + 1, c) in cross_positions and (r + 1, c + 1) in cross_positions:
            pygame.draw.line(screen, WHITE, (x, y), (x + CELL, y + CELL), 3)
        if (r, c + 1) in cross_positions and (r - 1, c) in cross_positions and (r - 1, c + 1) in cross_positions:
            pygame.draw.line(screen, WHITE, (x, y), (x + CELL, y - CELL), 3)

    for r, c in cross_positions:
        x = c * CELL + CELL // 2
        y = r * CELL + CELL // 2
        pygame.draw.circle(screen, WHITE, (x, y), 8)
        pygame.draw.circle(screen, (205, 133, 63), (x, y), 6)

    center_x = 4 * CELL + CELL // 2
    center_y = 3 * CELL + CELL // 2
    pygame.draw.circle(screen, WHITE, (center_x, center_y), 15, 3)

    for r in range(BOARD_SIZE):
        for c in range(BOARD_SIZE):
            if (r, c) in cross_positions:
                piece = board[r][c]
                if piece:
                    x = c * CELL + CELL // 2
                    y = r * CELL + CELL // 2
                    color = GEESE_COLOR if piece == 'G' else FOX_COLOR
                    pygame.draw.circle(screen, color, (x, y), CELL // 2 - 10)
                    pygame.draw.circle(screen, BLACK, (x, y), CELL // 2 - 10, 2)

    if selected:
        r, c = selected
        x = c * CELL + CELL // 2
        y = r * CELL + CELL // 2
        pygame.draw.circle(screen, HIGHLIGHT, (x, y), CELL // 2 - 5, 4)

    status = f"Turn: {'Geese' if turn == 'G' else 'Fox'}"
    txt = font.render(status, True, BLACK)
    screen.blit(txt, (10, HEIGHT - 50))

def draw_victory_animation(victory, frame):
    """Display victory animation"""
    pulse = abs((frame % 60) - 30) / 30.0
    
    if victory == 'D':
        msg = "Draw!"
        color = (200, 200, 50)
    elif victory == 'G':
        msg = "Geese Win!"
        color = GEESE_COLOR
    else:
        msg = "Fox Wins!"
        color = FOX_COLOR
    
    txt = big_font.render(msg, True, color)
    txt_rect = txt.get_rect(center=(WIDTH // 2, BOARD_SIZE * CELL // 2))
    
    background_rect = txt_rect.inflate(40, 20)
    s = pygame.Surface(background_rect.size, pygame.SRCALPHA)
    s.fill((255, 255, 255, int(200 * pulse)))
    screen.blit(s, background_rect)
    
    screen.blit(txt, txt_rect)
    
    small_txt = font.render("Press R to restart", True, BLACK)
    screen.blit(small_txt, (WIDTH // 2 - 80, HEIGHT - 50))

def inside(r, c):
    return (r, c) in cross_positions

def are_connected(r1, c1, r2, c2):
    """Check if two positions are directly connected on the board"""
    if not (inside(r1, c1) and inside(r2, c2)):
        return False
    
    dr = r2 - r1
    dc = c2 - c1
    
    # Check if it's a valid move direction (adjacent or diagonal)
    if abs(dr) > 1 or abs(dc) > 1:
        return False
    
    if dr == 0 and dc == 0:
        return False
    
    # For horizontal and vertical moves, always valid if both positions exist
    if dr == 0 or dc == 0:
        return True
    
    # For diagonal moves, check if both diagonal neighbors exist
    # This ensures there's actually a diagonal line drawn on the board
    if abs(dr) == 1 and abs(dc) == 1:
        # Check if it's part of a square with diagonals
        corner1 = (r1, c2)
        corner2 = (r2, c1)
        return inside(corner1[0], corner1[1]) and inside(corner2[0], corner2[1])
    
    return False

def valid_moves_for(r, c):
    piece = board[r][c]
    moves = []
    if not piece:
        return moves
    if piece == 'G':
        # Geese can only move up and sideways (not down)
        for dr in [-1, 0]:
            for dc in [-1, 0, 1]:
                if dr == 0 and dc == 0:
                    continue
                nr, nc = r + dr, c + dc
                if inside(nr, nc) and board[nr][nc] is None and are_connected(r, c, nr, nc):
                    moves.append((nr, nc))
    else:
        # Fox can move in all directions
        for dr in [-1, 0, 1]:
            for dc in [-1, 0, 1]:
                if dr == 0 and dc == 0:
                    continue
                nr, nc = r + dr, c + dc
                if inside(nr, nc) and board[nr][nc] is None and are_connected(r, c, nr, nc):
                    moves.append((nr, nc))
                # Jump (capture) - check path is valid
                jr, jc = r + 2 * dr, c + 2 * dc
                if (inside(nr, nc) and inside(jr, jc) and 
                    board[nr][nc] == 'G' and board[jr][jc] is None and
                    are_connected(r, c, nr, nc) and are_connected(nr, nc, jr, jc)):
                    moves.append((jr, jc))
    return moves

def apply_move(from_rc, to_rc):
    global board
    fr, fc = from_rc
    tr, tc = to_rc
    piece = board[fr][fc]
    captured = False
    if piece == 'F' and (abs(tr - fr) == 2 or abs(tc - fc) == 2):
        midr = (fr + tr) // 2
        midc = (fc + tc) // 2
        if board[midr][midc] == 'G':
            board[midr][midc] = None
            captured = True
    board[tr][tc] = piece
    board[fr][fc] = None
    return captured

def has_capture_moves(r, c):
    """Check if fox has capture moves available from current position"""
    if board[r][c] != 'F':
        return False
    for dr in [-1, 0, 1]:
        for dc in [-1, 0, 1]:
            if dr == 0 and dc == 0:
                continue
            nr, nc = r + dr, c + dc
            jr, jc = r + 2 * dr, c + 2 * dc
            if (inside(nr, nc) and inside(jr, jc) and 
                board[nr][nc] == 'G' and board[jr][jc] is None and
                are_connected(r, c, nr, nc) and are_connected(nr, nc, jr, jc)):
                return True
    return False

def count_geese():
    return sum(1 for r in range(BOARD_SIZE) for c in range(BOARD_SIZE) if board[r][c] == 'G')

def fox_has_moves():
    for r in range(BOARD_SIZE):
        for c in range(BOARD_SIZE):
            if board[r][c] == 'F':
                if valid_moves_for(r, c):
                    return True
    return False

def check_draw():
    """Check for draw - if same board state repeats 3 times"""
    current_state = board_to_string()
    count = board_history.count(current_state)
    return count >= 3

def check_victory():
    # Check for draw
    if check_draw():
        return 'D'
    # If no geese left, fox wins
    if count_geese() == 0:
        return 'F'
    # If fox has no moves, geese win
    if not fox_has_moves():
        return 'G'
    return None

def pos_from_mouse(pos):
    x, y = pos
    if y >= BOARD_SIZE * CELL:
        return None
    return (y // CELL, x // CELL)

def reset_game():
    global board, turn, selected, board_history, animation_frame
    board = init_board()
    turn = 'G'
    selected = None
    board_history = [board_to_string()]
    animation_frame = 0

def mainloop():
    global selected, turn, animation_frame, board_history
    running = True
    victory = None
    while running:
        clock.tick(FPS)
        animation_frame += 1
        
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            elif event.type == pygame.MOUSEBUTTONDOWN and event.button == 1 and not victory:
                p = pos_from_mouse(pygame.mouse.get_pos())
                if p:
                    r, c = p
                    if selected:
                        if (r, c) in valid_moves_for(*selected):
                            captured = apply_move(selected, (r, c))
                            # If fox captured and can capture again, give another turn
                            if turn == 'F' and captured and has_capture_moves(r, c):
                                selected = (r, c)
                            else:
                                turn = 'F' if turn == 'G' else 'G'
                                selected = None
                                board_history.append(board_to_string())
                            victory = check_victory()
                        else:
                            if board[r][c] and board[r][c] == turn:
                                selected = (r, c)
                            else:
                                selected = None
                    else:
                        if board[r][c] and board[r][c] == turn:
                            selected = (r, c)
            elif event.type == pygame.KEYDOWN:
                if event.key == pygame.K_r:
                    reset_game()
                    victory = None
        
        draw_board()
        
        if victory:
            draw_victory_animation(victory, animation_frame)
        
        pygame.display.flip()
    pygame.quit()
    sys.exit()

if __name__ == '__main__':
    mainloop()
