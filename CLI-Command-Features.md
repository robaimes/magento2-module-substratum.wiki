## Overview

Substratum ships with a slightly custom [`SymfonyStyle`][symfonystyle] class to make writing CLI commands (in my opinion) a bit more streamlined.

Some benefits of using a `SymfonyStyle` approach to commands include easy access to:

- Ask questions for user input. Including confirmation dialogs, choices, and multi-choice questions.
- A modified, but still customisable, progress bar
- Helper functions to eliminate repetitive message clutter and provide consistent output

The class can be found at: `Aimes\Substratum\Console\Style\SubstratumStyle`

*Fun fact: Magento does actually ship with a `MagentoStyle` class, however it is no longer utilised and is lacking in helper methods.*

## Usage

Usage is simple. 

1. Create a custom CLI command as per the [Magento documentation][magento-cli-docs]
2. Using a Factory, create an instance of the `SubstratumStyle` class
3. Use the instance helper classes as necessary

Documentation for the majority of helper functions can found on the [Symfony documentation][symfonystyle]. See 'Basic Usage'.

Some example code can be found below, which demonstrates some of the more commonly used helper methods:

```php
<?php

/**
 * Copyright © Rob Aimes - https://aimes.dev/
 * https://github.com/robaimes
 */

declare(strict_types=1);

namespace Vendor\Module\Console\Command;

use Aimes\Substratum\Console\Style\SubstratumStyleFactory;
use Magento\Framework\Console\Cli;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;

class Test extends Command
{
    /**
     * @param SubstratumStyleFactory $styleFactory
     *
     * @param string|null $name
     */
    public function __construct(
        private readonly SubstratumStyleFactory $styleFactory,
        string $name = null
    ) {
        parent::__construct($name);
    }

    /**
     * @inheritdoc
     */
    protected function configure(): void
    {
        $this->setName('vendor:module:test');
        $this->setDescription('Substratum test command');
        $this->setProcessTitle('Substratum test command');
        $this->setHelp('Help me Obi-Wan Kenobi, you\'re my only hope.');

        $this->setHidden(true);

        parent::configure();
    }

    /**
     * @inheritdoc
     */
    protected function execute(
        InputInterface $input,
        OutputInterface $output
    ): int {
        $io = $this->styleFactory->create([
            'input' => $input,
            'output' => $output,
        ]);

        $io->title('Substratum Example Command');
        $io->text('Example text');
        $io->section('Example section');

        foreach ($io->progressIterate(range(1, 5)) as $i) {
            sleep(1);
        }

        $io->confirm('Do you want to continue?');

        $io->choice('Which of the following is your favourite colour?', [
            'red',
            'green',
            'blue',
        ]);
        $io->choice('What pets you have? Multiple options can be selected with a comma-separated list. (e.g. 0,1)', [
            'dog',
            'cat',
            'rabbit',
            'fish',
        ]);

        $io->caution('Example warning');
        $io->error('Example error');
        $io->success('Example success');

        return Cli::RETURN_SUCCESS;
    }
}

```

This yields the following output:

<img width="971" alt="image" src="https://github.com/user-attachments/assets/7d6e3694-3ec4-473c-9bba-dd1d2187b8d4" />



[symfonystyle]:https://symfony.com/doc/current/console/style.html
[magento-cli-docs]:https://developer.adobe.com/commerce/php/development/cli-commands/custom/