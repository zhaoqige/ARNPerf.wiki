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
```
# pass hash pairs to sub
my %pos1 = (
  lat => 40,
  lng => 120
);
my %pos2 = (
  lat => 41,
  lng => 119
);

&gps_fence(\%pos1, \%pos2);

sub gps_fence {
  my ($pos1, $pos2) = @_;
  my $pos1_lat = $$pos1{lat};
  ...
}
```
