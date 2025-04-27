# Repeaters

## Introduction

## Specific methods

### each

`each(column: string, callback: (entry: Object, data: Object, entryId: string): undefined`
`each(callback: (entry: Object, data: Object, entryId: string) => void): undefined`

### map

`map(callback: (data: Object, key: string)): Object`

### setSorter

`setSorter(cmp: Component | Group | string, column: string): void`

### readOnly

`readOnly(ro: boolean = true): void

### add

`add(data: Object, id?: string): void`
`remove(id?: string): Object`