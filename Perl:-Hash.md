```
my %dev = (
  sn => 'CNBJ01001',
  model => 'ARN4433P'
);

while(($key => $value) = each %dev) {
  printf "%s => %s\n", $key, $value;
};

foreach $key (sort keys %dev) {
  $value = $dev{$key};
  printf "%s => %s\n", $key, $value;
};
```
