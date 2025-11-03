The **Sylphian/UserPets** add-on comes with four duel algorithms by default that determine the winner of a pet duel.  
Each algorithm implements `DuelAlgorithmInterface` and must define:

```php
public function calculateWinner(array $petA, array $petB): array;
```

- Parameters
  - `$petA`: The first pet’s data as an array
  - `$petB`: The second pet’s data as an array
- Returns
  - The winning pet’s data as an array

## Currently available algorithms

| Algorithm          | Description                                                                                                  | Source                                                                                                                                    |
|--------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| DefaultAlgorithm   | Simple 50/50 chance, ignores all pet stats.                                                                  | [DefaultAlgorithm.php](https://github.com/Sylphian-Network/Sylphian-UserPets/blob/master/Service/DuelAlgorithms/DefaultAlgorithm.php)     |
| CareBasedAlgorithm | Winner is more likely the pet with higher happiness and lower hunger/sleepiness stats.                       | [CareBasedAlgorithm.php](https://github.com/Sylphian-Network/Sylphian-UserPets/blob/master/Service/DuelAlgorithms/CareBasedAlgorithm.php) |
| ExpBasedAlgorithm  | Weighted probability using level, experience, and care stats. Higher experience increases chances.           | [ExpBasedAlgorithm.php](https://github.com/Sylphian-Network/Sylphian-UserPets/blob/master/Service/DuelAlgorithms/ExpBasedAlgorithm.php)   |
| WeightedAlgorithm  | Weighted probability based on level and care stats. Higher-level pets with better care stats win more often. | [WeightedAlgorithm.php](https://github.com/Sylphian-Network/Sylphian-UserPets/blob/master/Service/DuelAlgorithms/WeightedAlgorithm.php)   |

## Creating a Custom Algorithm
You can extend the duel system by defining your own algorithm class in another add-on:

### Directory Structure
```
src/addons/Vendor/Addon/Sylphian/UserPets/Service/DuelAlgorithms/
```

### Example: CheatAlgorithm.php
```php
<?php

namespace Vendor\Addon\Sylphian\UserPets\Service\DuelAlgorithms;

use Sylphian\UserPets\Service\DuelAlgorithms\DuelAlgorithmInterface;

class CheatAlgorithm implements DuelAlgorithmInterface
{
    public function calculateWinner(array $petA, array $petB): array
    {
        return $petA; // petA always wins
    }
}
```