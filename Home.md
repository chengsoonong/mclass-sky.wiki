# Some ideas for code development

## Profiling

python -m cProfile -o outfile.prof myscript.py

import pstats

p = pstats.Stats('outfile.prof')

p.sort_stats('cumulative').print_stats(10)

p.sort_stats('time').print_stats(10)

p.strip_dirs().sort_stats(-1).print_stats()
