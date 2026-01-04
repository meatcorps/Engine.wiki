# GridAnalyzerYX
## Use cases
This grid system is handy when you want to do anything smart with a grid. Because you can go and jump to neighbors, search for specific objects.

## Implementation
[SourceCode](https://github.com/meatcorps/Engine/blob/main/Meatcorps.Engine.Core/GridSystem/GridAnalyzerYX.cs)

## Examples

### Check for walkable locations. This is used in CyberMaze:
```
var analyzer = new GridAnalyzerYX<char>(levelData);
var allowedDirections = new List<PointInt>();
var allDirections = new PointInt[]
            { new PointInt(-1, 0), new PointInt(1, 0), new PointInt(0, -1), new PointInt(0, 1) };
foreach (var direction in allDirections)
{
    var exist = analyzer.Neighbor(position, direction, out var neighbor);
    if (((!exist) || neighbor != '#') && walkable)
        allowedDirections.Add(direction);
}                            
```

### Search for a specific char used in Snake
```
var analyzer = new GridAnalyzerYX<char>(levelData);
foreach (var position in analyzer.NeighborEqualSearch('2', player2Position))
                    playerPositions.Add(position);
```