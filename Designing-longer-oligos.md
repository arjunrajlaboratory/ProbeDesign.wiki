If you want to design longer oligos, you will need to adjust some parameters. The problem is that the default free energy range allowed is tuned for 20mers, so if you do something longer, the free energy change of e.g. a 30mer will be well outside the allowed range of free energies. In the end, one has to pick this range empirically to try and get it centered around 45% GC content. 

Here's an example for 40mers:

```
findprobesHD('mKit_promoter.txt', 96, 'outfilename', ...
'mKit_promoter_96oligos_40mer_targetGFE60_thermoDNA', 'species', 'mouse', 'oligolength', 40, ...
'allowableGibbsFE', [-100, 0], 'targetGibbsFE',-60, 'thermoparams','DNA');
```

And here's one for 30mers:

```
findprobesHD('CPS1_intron_shortest.txt', 96, 'outfilename', ...
'CPS1_intron_shortest_30mer_target-40', 'species', 'human', 'oligolength', 30, ...
'allowableGibbsFE', [-50, -30], 'targetGibbsFE', -40);
```

<img width="843" alt="image" src="https://user-images.githubusercontent.com/13998824/200660791-a2e25638-a28b-4ceb-9ac2-77ef9cedd1f8.png">
