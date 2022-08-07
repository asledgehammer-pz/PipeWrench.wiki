# Example
```ts
import { EventEmitter } from 'PipeWrench-Events';

// Define/Export a listener type
export type MusicTrackUpdateListener = (
    track: string,
    volume: number
) => void;

// Create/Export the event
export const MusicTrackUpdate = new EventEmitter<MusicTrackUpdateListener>('MusicTrackUpdate');

// Create an event listener
const onMusicTrackUpdate: MusicTrackUpdateListener = (track: string, volume: number) => {
    print(`Playing Track: ${track} (Volume: ${volume})`);
};

// Add event listener
MusicTrackUpdate.addListener(onMusicTrackUpdate);

// Remove event listener
MusicTrackUpdate.removeListener(onMusicTrackUpdate);
```