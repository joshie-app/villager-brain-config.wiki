# Performance

Villager Brain Config aims to be almost invisible to performance and may even outperform vanilla.

## Benchmarks

### Test Setup
- **250 villagers** summoned in a grid
- Each assigned to a unique workstation
- Measured with Spark profiler

NOTE: The floor of the test was not very varied (grass, paths, gold blocks), so it was somewhat biased towards the system that implemented caching optimizations. It would most likely be different if 250 villagers were all pathfinding on different blocks. I will test again in the future.

### Results
| Scenario   | VillagerEntity.tick() |
|------------|-----------------------|
| Vanilla    | **9.39ms**            |
| With VBC   | **5.68ms**            |

Total mod tick time: `1.75ms`

### Optimizations
- **Tick-local caches** prevent redundant calculations.
- **Global caching** shares results between villagers in the same tick.
- **Fused logic** replaces multiple vanilla lookups with a single fast check.
